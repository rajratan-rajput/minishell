 # 🐚 MiniShell – Unix-Like Shell Implementation in C

A custom Unix-like shell implemented in C that replicates core behavior of Bash, including command execution, pipelines, redirections, environment variable expansion, and signal handling.

🔗 Repository: https://github.com/rajratan-rajput/minishell

---

## 🚀 Features

- Command execution using `fork()` and `execve()`
- Multiple pipes support (`|`)
- Input and output redirection (`<`, `>`, `>>`)
- Here-document (`<<`)
- Built-in commands:
  - `echo`
  - `cd`
  - `pwd`
  - `export`
  - `unset`
  - `env`
  - `exit`
- Environment variable expansion (`$HOME`, `$PATH`, `$?`)
- Proper signal handling (`Ctrl+C`, `Ctrl+D`, `Ctrl+\`)
- Process management and pipeline execution
- Modular architecture (lexer → parser → executor)

---

## 🏗️ Architecture Overview

User Input  
   ↓  
Tokenization (Lexer)  
   ↓  
Parsing (Build Command Structure)  
   ↓  
Execution Engine  
   ↓  
Redirections & Pipes Handling  
   ↓  
Signal Management  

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

### Requirements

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
- File descriptor manipulation using `dup2()`
- Inter-process communication using `pipe()`
- Signal handling with `SIGINT`, `SIGQUIT`
- Environment variable management
- Command parsing & lexical analysis
- Memory management in C

---

## 📌 Limitations

- Background job control (`&`) not implemented
- Wildcard expansion (`*`) not supported

---

## 👨‍💻 Author

Raj Rajput  
M.Tech Computer Science & Engineering  
Systems Programming & Operating Systems Enthusiast  

GitHub: https://github.com/rajratan-rajput