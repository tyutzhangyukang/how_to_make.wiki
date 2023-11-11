使用Makefile进行C或C++语言编译和使用gdb进行调试是两个重要的软件开发技能。

### 使用Makefile进行C/C++编译

1. **创建Makefile**:
   - 在项目根目录下创建一个名为 `Makefile` 的文件。
   - Makefile通常包含多个规则，格式如下：
     ```
     target: dependencies
         commands
     ```

2. **编写规则**:
   - 指定编译器：对于C使用 `gcc`，对于C++使用 `g++`。
   - 定义编译选项：例如 `-Wall`（显示所有警告）。
   - 指定目标和依赖关系。
   - 添加编译命令。

3. **示例Makefile**:
   ```makefile
   all: program

   program: main.o utils.o
       g++ main.o utils.o -o program

   main.o: main.cpp
       g++ -c main.cpp

   utils.o: utils.cpp
       g++ -c utils.cpp

   clean:
       rm -rf *.o program
   ```
   - `all` 是默认目标，依赖于 `program`。
   - `program` 依赖于 `main.o` 和 `utils.o`。
   - `clean` 目标用于清除编译生成的文件。

4. **运行Makefile**:
   - 在终端中导航到包含Makefile的目录。
   - 运行命令 `make` 来编译和链接程序。
   - 运行 `make clean` 清除编译生成的文件。


### Makefile常用参数

1. **通用参数**:
   - `-C <directory>`: 在指定的目录下执行make。
   - `-f <file>`: 指定一个非标准名称的Makefile文件。
   - `-j <jobs>`: 同时运行多个作业。例如，`-j4` 同时运行4个作业。
   - `-k`: 即使发生错误，也继续尽可能多地处理其他规则。
   - `-n`: 打印将要执行的命令，但不实际执行它们。
   - `-s`: 静默模式，不打印执行的命令。
   - `-v`: 显示make的版本信息。

2. **环境变量**:
   - `CC`: C编译器，默认为 `gcc`。
   - `CXX`: C++编译器，默认为 `g++`。
   - `CFLAGS`: C编译器的选项。
   - `CXXFLAGS`: C++编译器的选项。
   - `LDFLAGS`: 用于链接的选项。

### 编译选项

1. **CFLAGS和CXXFLAGS**:
   - `-g`: 添加调试信息到可执行文件，用于后续使用gdb调试。
   - `-O, -O2, -O3`: 优化等级。`-O2` 和 `-O3` 为更高级别的优化。
   - `-Wall`: 显示所有警告。
   - `-Wextra`: 显示额外的警告。
   - `-pedantic`: 使编译器更严格地遵循标准。
   - `-std=c99`, `-std=c11`, `-std=c++11`, `-std=c++14` 等: 指定编译器遵循特定的C/C++标准。

2. **LDFLAGS**:
   - `-L`: 指定库文件的搜索路径。
   - `-l`: 链接时使用的库。例如，`-lm` 链接数学库。

### 示例Makefile（包含参数和选项）

```makefile
CC=gcc
CXX=g++
CFLAGS=-Wall -g
CXXFLAGS=-Wall -g
LDFLAGS=-lm

all: program

program: main.o utils.o
    $(CXX) $(LDFLAGS) main.o utils.o -o program

main.o: main.cpp
    $(CXX) $(CXXFLAGS) -c main.cpp

utils.o: utils.cpp
    $(CXX) $(CXXFLAGS) -c utils.cpp

clean:
    rm -rf *.o program
```

在这个示例中：
- 使用 `gcc` 和 `g++` 作为C和C++编译器。
- 编译选项 `-Wall -g` 被添加到 `CFLAGS` 和 `CXXFLAGS` 中。
- 链接选项 `-lm` 表示链接数学库。




### 使用gdb进行调试

1. **编译时添加调试信息**:
   - 使用 `-g` 选项编译你的C或C++程序。例如：
     ```
     gcc -g program.c -o program
     ```

2. **启动gdb**:
   - 在终端中输入 `gdb program`（`program` 是你的可执行文件）。

3. **设置断点**:
   - 在gdb中，使用 `break` 或 `b` 命令设置断点。例如：
     ```
     break main
     ```

4. **运行程序**:
   - 使用 `run` 或 `r` 命令开始执行程序。

5. **程序执行和观察**:
   - 使用 `next` 或 `n` 单步执行代码。
   - 使用 `continue` 或 `c` 继续执行到下一个断点。
   - 使用 `print` 或 `p` 命令查看变量值。

6. **退出gdb**:
   - 使用 `quit` 或 `q` 命令退出gdb。


### 详解

### 启动和退出

- **启动GDB**:
  - `gdb <program>`: 启动GDB并加载名为 `<program>` 的程序。
  - `gdb <program> <coredump>`: 使用核心转储文件启动调试。

- **退出GDB**:
  - `quit` 或 `q`: 退出GDB。

### 断点和监视点

- **设置断点**:
  - `break <function>` 或 `b <function>`: 在指定函数的开始处设置断点。
  - `break <file>:<line>`: 在指定文件的指定行设置断点。
  - `break ... if <condition>`: 设置条件断点。

- **查看断点**:
  - `info breakpoints`: 显示所有断点的信息。

- **删除断点**:
  - `delete breakpoint <number>`: 删除特定编号的断点。

- **设置监视点**:
  - `watch <variable>`: 当指定变量的值改变时，程序将停止。

### 控制程序执行

- **运行程序**:
  - `run` 或 `r`: 开始运行程序。

- **单步执行**:
  - `step` 或 `s`: 执行下一行代码，如果是函数调用，则进入函数。
  - `next` 或 `n`: 执行下一行代码，对函数调用不进入函数体。

- **继续执行**:
  - `continue` 或 `c`: 从当前位置继续执行，直到遇到下一个断点。

- **暂停执行**:
  - `interrupt` 或 `Ctrl+C`: 暂停正在运行的程序。

### 查看和修改数据

- **打印变量值**:
  - `print <expression>` 或 `p <expression>`: 打印表达式的值。

- **查看函数调用栈**:
  - `backtrace` 或 `bt`: 显示当前函数调用栈。

- **切换栈帧**:
  - `frame <number>`: 切换到特定的栈帧。

- **查看内存**:
  - `x/<n><format><unit> <address>`: 以指定格式查看内存。例如，`x/10xw 0x404050`。

- **修改变量值**:
  - `set var <variable>=<value>`: 修改变量的值。

### 其他有用命令

- **查看源代码**:
  - `list <function>`: 显示特定函数的源代码。
  - `list <line>`: 显示指定行附近的源代码。

- **设置断点命中计数**:
  - `ignore <breakpoint number> <count>`: 设置断点被忽略的次数。

- **记录和回放**:
  - `record`: 开始记录程序执行。
  - `reverse-continue` 和 `reverse-step`: 反向执行程序。

- **配置GDB**:
  - `set <option>`: 设置GDB选项。
  - `show <option>`: 显示GDB选项的当前值。

