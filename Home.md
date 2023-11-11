使用Makefile进行C或C++语言编译和使用gdb进行调试是两个重要的软件开发技能。这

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

