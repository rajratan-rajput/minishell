<h1 align="center">🐚 MiniShell</h1>
<h3 align="center">Unix-Like Shell Implementation in C</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c" />
  <img src="https://img.shields.io/badge/Platform-Linux-black?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/System-POSIX-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Build-GCC-red?style=for-the-badge&logo=gnu" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

---

## 🚀 Overview

**MiniShell** is a custom Unix-like command-line shell built in C that replicates core behavior of Bash, including command execution, pipelines, redirections, environment variable expansion, and signal handling.

This project demonstrates strong understanding of:
- Operating Systems
- Process Management
- Inter-Process Communication
- Low-level Linux System Calls

🔗 Repository: https://github.com/rajratan-rajput/minishell

---

## ✨ Features

- 🔹 Command execution using `fork()` and `execve()`
- 🔹 Multiple pipes support (`|`)
- 🔹 Input and output redirection (`<`, `>`, `>>`)
- 🔹 Here-document (`<<`)
- 🔹 Built-in commands:
  - `echo`
  - `cd`
  - `pwd`
  - `export`
  - `unset`
  - `env`
  - `exit`
- 🔹 Environment variable expansion (`$HOME`, `$PATH`, `$?`)
- 🔹 POSIX signal handling (`Ctrl+C`, `Ctrl+D`, `Ctrl+\`)
- 🔹 Modular architecture (Lexer → Parser → Executor)

---

## 🏗️ Architecture Flow

```
User Input
   ↓
Tokenization (Lexer)
   ↓
Parsing (Command Structure Creation)
   ↓
Execution Engine
   ↓
Redirections & Pipes Handling
   ↓
Signal Management
```

---

## 📂 Project Structure

```
src/
 ├── main.c
 ├── input.c
 ├── parse.c
 ├── tokens.c
 ├── commands_execute.c
 ├── redirections.c
 ├── heredoc.c
 ├── builtins_*.c
 ├── environment.c
 └── signals.c
```

---

## ⚙️ Installation & Setup

### 📌 Requirements

- Linux / WSL (Ubuntu recommended)
- GCC
- libreadline-dev

### Install Dependencies

```bash
sudo apt update
sudo apt install build-essential libreadline-dev
```

### Build & Run

```bash
make
./minishell
```

---

## 🧪 Example Usage

```bash
ls
ls | wc -l
ls | grep .c | wc -l
ls > output.txt
cat < output.txt
echo $HOME
```

---

## 🧠 Technical Concepts Demonstrated

- Process creation using `fork()`
- Program execution using `execve()`
- File descriptor duplication using `dup2()`
- Inter-process communication using `pipe()`
- POSIX signal handling (`SIGINT`, `SIGQUIT`)
- Environment variable management
- Command parsing & lexical analysis
- Memory management in C

---

## 📌 Limitations

- Background job control (`&`) not implemented
- Wildcard expansion (`*`) not supported

---

## 👨‍💻 Author

**Raj Rajput**  
M.Tech Computer Science & Engineering  
Systems Programming & Operating Systems Enthusiast  

GitHub: https://github.com/rajratan-rajput