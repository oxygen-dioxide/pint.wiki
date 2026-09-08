# 添加对 numpy 函数的支持
pint 中的 numpy 支持位于`pint/facets/numpy/numpy_func.py`。

## numpy 函数实现
numpy函数实现的基本方式是使用`@implements`装饰器。其语法为：
```py
@implements(numpy_func_string, func_type)
def _some_func(arg1, arg2, ...):
    ...
```
其中，`numpy_func_string`为要支持的 numpy 函数名，func_type为`"function"`（numpy 函数）或`"ufuncs"`（numpy 数组方法）。函数将代替原本的 numpy 函数。这个函数中应该做以下几件事：
- 检查输入参数是否符合要求，并将同类物理量的不同单位转换为其中第一个有单位参数的单位。（例如：在计算 1m + 2cm 之前，会先转换为 1m + 0.02m）
- 使用原本的 numpy 函数对输入参数的数值(magnitude)进行计算。
- 创建输出物理量对象，数值为 numpy 函数的输出值，单位为由输入单位推导出的输出单位，返回。

### 单独实现
对于复杂的函数，需要为每个函数单独编写实现。例如
```py
@implements("geomspace", "function")
def _geomspace(start, stop, num=50, endpoint=True, dtype=None, axis=0):
    if all(not _is_quantity(arg) for arg in (start, stop)):
        return np.geomspace(start, stop, num, endpoint, dtype, axis)
    first_input_units = _get_first_input_units((start, stop))
    if not _is_quantity(start):
        start = start * first_input_units._REGISTRY.parse_units("dimensionless")
    if not _is_quantity(stop):
        stop = stop * first_input_units._REGISTRY.parse_units("dimensionless")

    start = _base_unit_if_needed(start)
    stop = _base_unit_if_needed(stop)
    (start, stop), output_wrap = unwrap_and_wrap_consistent_units(start, stop)
    return output_wrap(np.geomspace(start, stop, num, endpoint, dtype, axis))
```

### 共用实现
如果多个函数的参数格式和单位转换关系相同，则可以共用实现。例如：
```py
def implement_mul_func(func):
    # If NumPy is not available, do not attempt implement that which does not exist
    if np is None:
        return
    if "." not in func_str:
        func = getattr(np, func_str, None)
    else:
        parts = func_str.split(".")
        module = np
        for part in parts[:-1]:
            module = getattr(module, part, None)
        func = getattr(module, parts[-1], None)

    # if NumPy does not implement it, do not implement it either
    if func is None:
        return

    @implements(func_str, "function")
    def implementation(a, b, **kwargs):
        a, b = _dimensionless_if_needed(a, b)
        a = _base_unit_if_needed(a)
        b = _base_unit_if_needed(b)
        units = a.units * b.units
        mag = func(a._magnitude, b._magnitude, **kwargs)
        return mag * units
```

以下是常用的共用实现：

#### implement_consistent_units_by_argument
输出沿用输入参数中的某一个的单位，或者要求输入参数中的多个为同类物理量，且输出沿用该单位或无单位

其定义形式为：
```py
implement_consistent_units_by_argument(func_str, unit_arguments, wrap_output=True)
```

其中：
- `func_str`：要支持的 numpy 函数名（如 `"mean"`、`"clip"`）。
- `unit_arguments`：标识该函数中哪些参数是带单位的物理量。可以是单个字母的参数名（字符串），也可以是参数名的列表（`["start", "stop"]`）。
- `wrap_output`：是否用输入单位重新包装输出。为 `False` 时输出为无单位（如 `searchsorted`）。

#### strip_unit_input_output_ufuncs
忽略输入的单位，输出为无单位的裸数值。这些 ufunc 的结果与单位无关，例如测试输入是否为零、是否有限、符号位等。


#### matching_input_bare_output_ufuncs
要求所有输入为同类物理量（转换到第一个输入的单位），但输出为无单位的裸数值。这类 ufunc 通常是比较运算，结果为布尔值，没有物理意义。


#### set_units_ufuncs
按字典指定输入和输出单位：`(in_unit, out_unit)`，输入先转换为`in_unit`再取 magnitude 交给 numpy ufunc 计算，输出用`out_unit`包装。三角函数（输入弧度）、反三角函数（输出弧度）、指数/对数函数（输入输出无量纲）属于此类。

```py
set_units_ufuncs = {
    "cumprod": ("", ""),
    "arccos": ("", "radian"),   # 反三角函数：输入无量纲，输出弧度
    "exp": ("", ""),            # 指数/对数：输入输出无量纲
    "sin": ("radian", ""),      # 三角函数：输入弧度，输出无量纲
    "radians": ("degree", "radian"),
    "degrees": ("radian", "degree"),
    "deg2rad": ("degree", "radian"),
    "rad2deg": ("radian", "degree"),
    ...
}
```
实现方式：
```py
for ufunc_str, (in_unit, out_unit) in set_units_ufuncs.items():
    implement_func("ufunc", ufunc_str, input_units=in_unit, output_unit=out_unit)
```
注意：`in_unit`为`""`（空字符串）时表示无量纲；`out_unit`为`""`时表示输出为无量纲。

#### matching_input_copy_units_output_ufuncs
要求所有输入为同类物理量，输出沿用第一个输入的单位。这类 ufunc 不改变输入量的物理含义，如`max`、`mean`、`min`、`round`、`hypot`等。

#### copy_units_output_ufuncs
忽略除第一个输入外的其他输入单位，输出沿用第一个输入的单位。用于`ldexp`、`fmod`、`mod`、`remainder`等。这类 ufunc 的第二个参数本身不携带物理单位（如取模的模数），或其结果与第二个参数的单位无关。

#### op_units_output_ufuncs
输出单位由输入单位通过某种运算`unit_op`决定，具体运算见`get_op_output_unit`。例如`multiply`的输出单位为输入单位之积（"mul"），`sqrt`的输出单位为输入单位的平方根（"sqrt"）。

```py
op_units_output_ufuncs = {
    "var": "variance",     # 方差：单位平方
    "multiply": "mul",     # 乘法：单位相乘
    "true_divide": "div",  # 除法：单位相除
    "divide": "div",
    "floor_divide": "div",
    "sqrt": "sqrt",        # 平方根
    "cbrt": "cbrt",        # 立方根
    "square": "square",    # 平方
    "reciprocal": "reciprocal",  # 倒数
    "std": "delta",        # 标准差：沿用 delta 单位
    "sum": "sum",
    "cumsum": "sum",
    "cumulative_sum": "sum",
    "matmul": "mul",       # 矩阵乘法：单位相乘
}
```
实现方式：
```py
for ufunc_str, unit_op in op_units_output_ufuncs.items():
    implement_func("ufunc", ufunc_str, input_units=None, output_unit=unit_op)
```

#### implement_func
这是上述所有行为集合的基础。它的定义是：
```py
implement_func(func_type, func_str, input_units=None, output_unit=None)
```
- `func_type`：`"function"`（numpy 函数）或`"ufunc"`（numpy ufunc）。
- `func_str`：要支持的 numpy 函数名（支持子模块，如`"linalg.norm"`）。
- `input_units`：控制如何将输入参数转换为 magnitude 再交给 numpy：
  - `pint.Unit`：将所有参数和关键字参数先转换到该单位再取 magnitude。
  - `"all_consistent"`：将所有参数和关键字参数转换到第一个带单位 Quantity 的单位。
  - 其他字符串：被解析为单位，所有参数转换到该单位。
  - `None`：不做单位转换，仅剥离单位（取 magnitude）。
- `output_unit`：控制输出的单位：
  - `pint.Unit`：用指定单位包装输出。
  - `"match_input"`：用第一个带单位 Quantity 的单位包装输出。
  - 一个`unit_op`字符串：通过`get_op_output_unit`由输入单位推导输出单位。
  - 其他字符串：被解析为单位，作为输出单位。
  - `None`：返回裸 magnitude，无单位。


#### implement_mul_func
为"单位相乘"的多个 numpy 函数提供共用实现，如`cross`、`dot`、`inner`、`outer`、`tensordot`、`convolve`、`matvec`等。这些函数的输出单位为输入参数单位之积。


#### implement_solve_func
与`implement_mul_func`类似，但输出单位为输入单位之商（`b.units / a.units`），用于求解线性方程组，如`linalg.solve`、`linalg.tensorsolve`、`linalg.lstsq`。对于方程 `A·x = b`，解 `x` 的单位为 `b` 的单位除以 `A` 的单位。


#### implement_consistent_units_by_argument
对指定参数做单位一致性转换，输出沿用输入单位。其定义形式为：
```py
implement_consistent_units_by_argument(func_str, unit_arguments, wrap_output=True)
```
- `func_str`：要支持的 numpy 函数名（如`"mean"`、`"clip"`、`"linspace"`）。
- `unit_arguments`：标识该函数中哪些参数是带单位的物理量。可以是单个参数名（字符串），也可以是参数名的列表（`["start", "stop"]`）。
- `wrap_output`：是否用输入单位重新包装输出。为`False`时输出为无单位（如`searchsorted`）。

实现会跳过值为`None`的指定参数（如`clip`的`a_min`/`a_max`为`None`时），只对非`None`的带单位参数做一致性转换。


#### 其他共用实现
- `implement_close`：实现`isclose`与`allclose`。`atol`若为裸数值则视为第一个输入`a`的单位下的容差。
- `implement_atleast_nd`：实现`atleast_1d`、`atleast_2d`、`atleast_3d`，每个输出沿用各自原始输入的单位。
- `implement_single_dimensionless_argument_func`：实现`cumprod`与`nancumprod`。累积乘积只有对无量纲量才单位一致，故输入先转换为无量纲。
- `implement_prod_func`：实现`prod`与`nanprod`。输出单位由参与连乘的元素个数（维度）决定，即`a.units ** 维度`。
- `implement_eq_ne_ufunc`：实现`equal`与`not_equal`。与其余比较 ufunc 不同，维度不兼容时不应报错，而应遵循 Python 的`==`/`!=`语义返回`False`/`True`。
- `implement_mul_func`、`implement_solve_func` 等使用`@implements`装饰器的函数，除上述集合外，还有针对特殊情况的单独实现（如`_add`、`_subtract`、`_modf`、`_frexp`、`_power`等）。

#### get_op_output_unit
`op_units_output_ufuncs`与`implement_func`中的`output_unit`为`unit_op`字符串时，由该函数根据输入单位推导输出单位。其签名：
```py
get_op_output_unit(unit_op, first_input_units, all_args=None, size=None)
```
支持的`unit_op`及对应单位运算：
- `"sum"`：沿用`first_input_units`，若非倍比单位则抛出`OffsetUnitCalculusError`。
- `"mul"`：所有参数单位之积（乘法）。
- `"delta"`：`first_input_units`的 delta 版本（差值），非倍比单位使用 delta 单位。
- `"delta,div"`：同`"delta"`，但除以其余参数的单位。
- `"div"`：第一个参数单位除以其余参数单位。
- `"variance"`：`first_input_units`的平方，若非倍比单位则抛出`OffsetUnitCalculusError`。
- `"square"`：`first_input_units`的平方。
- `"sqrt"`：`first_input_units`的平方根。
- `"cbrt"`：`first_input_units`的立方根。
- `"reciprocal"`：`first_input_units`的倒数。
- `"size"`：`first_input_units`的`size`次方。
- `"invdiv"`：`"div"`的逆，其余参数单位之积除以第一个参数单位。

其中，涉及乘法/除法/平方/开方等操作的`unit_op`（`"mul"`、`"div"`、`"square"`、`"sqrt"`、`"cbrt"`、`"reciprocal"`、`"variance"`等）都会调用`_validated_muldiv_unit`对非倍比单位做检查，因为非倍比单位不允许参与乘除运算。

# 注意事项
## 有多个参数的函数，不一定都是带单位的物理量
在对有多个参数的函数实现支持时，应考虑用户输入的一些参数是带单位的物理量，另一些参数是裸 numpy 数组或裸 python 数值的情形。裸数值应该被视为无量纲量参与运算。可以用`_dimensionless_if_needed`为裸数值赋予该单位系统下的无量纲(dimensionless)。


## 考虑函数在数学上是否允许非倍比单位
在 pint 中，温度由非倍比单位(non-multiplicative unit)表示，例如摄氏度`degC`和华氏度`degF`。非倍比单位具有非零的偏移量(offset)。

从数学意义上说，一个函数能否支持非倍比单位，取决于它是否是**保持偏移（offset-preserving）的仿射函数**。

设温度的真实物理量（基单位）为 $T$，非倍比单位表示的数值为 $t$，偏移量为 $c$，缩放系数为 $a$，则有仿射关系：

$$T = a\, t + c$$

例如对于摄氏度 $a = 1,\ c = 273.15$；对于华氏度 $a = 5/9,\ c = 255.37\dots$。

如果函数 $f$ 作用在数值 $t$ 上，我们希望在非倍比单位下计算 $f(t)$ 等价于先换算到基单位算 $f(T)$ 再换回来，即要求 $f$ 满足：

$$f\big(a\,t + c\big) = a\, f(t) + c$$

也就是说 $f$ 必须是**保持偏移的线性（或仿射）运算**，例如：
- 平移（加上以对应的 delta 单位为量纲的常数差值）：$t \mapsto t + \Delta$
- 取平均：$\frac{1}{n}\sum t_i$，因为 $\frac{1}{n}\sum (a t_i + c) = a\frac{1}{n}\sum t_i + c$
- 取最大/最小值：$\max_i(a t_i + c) = a\max_i t_i + c$
- 中位数、分位数等"保序"的统计量

这些函数都满足 $f(T) = a\,f(t) + c$，因此结果仍能用原来的非倍比单位正确表示。

反过来，**不满足**上述性质的函数不能支持非倍比单位，包括：
- `sum`、`cumsum`、`cumulative_sum`：$\sum (a t_i + c) = a\sum t_i + n c \ne a\sum t_i + c$，偏移量被乘了元素个数 $n$，无法再用原单位表示。
- `multiply`、`divide`、`sqrt`、`square`、`reciprocal`、`power`、`dot`、`cross` 等乘除/幂/内积运算：非倍比单位的偏移量无法参与乘法，必须先将非倍比单位转换为基单位。

可以用一句话概括：**只有"保持偏移的仿射变换"才能以非倍比单位作为输入或输出；任何涉及加和重复计数、或乘除幂等非仿射运算的函数，都会破坏偏移的保持性，因而不支持非倍比单位。**

在 pint 的具体实现中，这一点体现在：
- `"sum"`遇到非倍比单位时会抛出`OffsetUnitCalculusError`。
- `"delta"`（以及使用`"delta"`的`std`）、`cov`遇到非倍比单位时使用 delta 单位（温度差），而不是温度本身，从而正确表达。
- 所有涉及乘除的运算（`"mul"`、`"div"`、`"square"`、`"sqrt"`、`"cbrt"`、`"reciprocal"`等）通过`_validated_muldiv_unit`检查，遇到非倍比单位即抛出`OffsetUnitCalculusError`。
- `mean`、`max`、`min`、`median`等保持偏移的统计量使用`"match_input"`输出单位，直接沿用输入单位，因而支持非倍比单位。
- `isnan`、`isinf`、`size`等函数的运作方式与单位无关，所以支持非倍比单位。

如果用户仍然需要对摄氏温度进行不支持非倍比单位的函数运算，那么他应该自行取`.magnitude`再调用函数。