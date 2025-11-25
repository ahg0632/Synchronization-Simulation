# Synchronization

Assignment to simulate synchronization of motors through semaphores, mutexes, condition variables, through multithreading

## Description

This simulation uses semaphores to control the limited acess to a motor given a process that needs one. The condition variable is used to notify other threads when a motor becomes available. Mutexes are used to ensure modifications happen one at a time without race conditions.

## Setup

**Requirements:**

- IDE of choice
- C++ compiler
- C++ plugins (Optional)

*MinGW Installer: [mingw](https://www.msys2.org/)*

*VSCode C++: [docs](https://code.visualstudio.com/docs/languages/cpp)*

### Run

- Navigate active directory in console to the respective file path from the files in the repo. Ex.`~/myFile`
- Run the following commmand to compile

```bash
//For g++
g++ main.cpp -o main

//For gcc
gcc main.cpp -o main

//To compile multiple cpp files (versions given)
g++ *.cpp -o main
gcc *.cpp -o main
```

- Run the following command to run the file

```bash
./main

//Another option
main.exe

//main is synonymous with what you named the output file to be after the -o flag
```

### VScode Run Option

- press `F5` to run with debugging by default or `Ctrl+F5` to run without debugging
- If different keybinds look for the ribbon at the top and look for `Run` and look at the dropdown for the run commands
- Select `Run Without Debugging` or `Start Debugging`

### Terminate

- Focus on the terminal window in the IDE
- Press the following keystrokes `Ctrl+c` to terminate the program
