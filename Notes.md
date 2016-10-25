### 1. `__all__`

`__all__`定义了使用`from <module> import *`导入某个模块的时候能导出的符号（如变量，函数，类等），若没有定义该变量则导出module中所有不以下划线开头（私有）的成员。需要注意的是`__all__`只影响`from <module> import *`这种导入方式，对于`from <module> import <member>`导入方式并没有影响，仍然可以从外部导入。