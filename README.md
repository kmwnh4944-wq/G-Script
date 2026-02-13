# 🚀 GSK Ultimate Runtime Engine (The Beast) - V1.0

GSK is a high-performance, lightweight, and cross-platform scripting language built in pure C. It is designed for system automation, rapid prototyping, and complex logical operations with a focus on raw memory efficiency.



## 🌟 Key Features
- **Dynamic Memory Management:** Real-time allocation for strings and arrays.
- **Cross-Platform Kernel:** Seamless execution on Windows (NT) and Unix (POSIX).
- **Advanced Logic Unit:** Full support for math, comparisons, and power operations.
- **System Bridge:** Direct interaction with OS commands, file systems, and networking.
- **Automation Ready:** Built-in process killer, file reader/writer, and downloader.

---

## 📚 Language Reference (How to learn GSK)

### 1. Variables & Data Types
GSK supports Numbers (Double), Strings, and Dynamic Arrays.
- `1 @VAR : VALUE` -> Define a number.
- `1 @VAR : "TEXT"` -> Define a string.
- `1 @VAR ARRAY : SIZE` -> Initialize a dynamic array.

### 2. Output System
Use the `>` operator to print to the console.
- `> "Hello World"` -> Prints raw text.
- `> @VAR` -> Prints variable value.
- `> @ARRAY[0]` -> Prints specific array element.

### 3. Math & Logic (The 'H' Hub)
Syntax: `H @TARGET : OPERAND_A OPERATOR OPERAND_B`
- **Operators:** `+`, `-`, `*`, `/`, `^`, `%`
- **Logic:** `==` (Equal), `!=` (Not Equal), `>` (Greater), `<` (Less)

### 4. Control Flow (Loops & Ifs)
- **Loops:** `7 COUNT : COMMAND` -> Repeat a command N times.
- **Conditions:** `8 @VAR : COMMAND` -> Execute if `@VAR > 0`.

### 5. System Commands
- `13 "COMMAND"` -> Execute OS shell command.
- `17 "file.txt" : @VAR` -> Read file content into a variable.
- `20 "URL" : "PATH"` -> Download file from the internet.
- `25 "process.exe"` -> Terminate a running process.
- `T MS` -> Delay execution (Milliseconds).

---

## 🛠 Installation & Compilation
To build **The Beast**, use any C compiler (GCC/Clang/MSVC):
```bash
gcc gsk_engine.c -o gsk -lm
