# Hello World!

## Introduction

Welcome to the wonderful world of program development! In this lab we are going
to get your computer setup for program development, and we're going to try
some of the tools to make sure they're working.

If your computer needs to be setup, please follow the instructions in
[SETUP.md](./SETUP.md) so you can do the rest of the lab.

As you may have seen in the setup section, we will be working with a Command
Line Interpreter (CLI) often called a Command Shell, because it is a thin layer
over the Operating System. A shell is just a program that runs other programs,
and many of the programs are standardized so that they act the same way on
different operating systems.
If you are unused to using the terminal here is a brief [introduction](https://www.freecodecamp.org/news/command-line-for-beginners/).

## Hello World!

You can look at the repository in Github at
[https://github.com/uofa-mctr294/hello-world](https://github.com/uofa-mctr294/hello-world).
Copy the `Code` link as shown in the figure below:

![Copy github link](./images/github-code.png)

Issue the `git clone` command in your WSL terminal to download the repository
onto your machine:

![Clone repo](./images/clone.png)

The `ls` ([list](https://man7.org/linux/man-pages/man1/ls.1.html) command
shows the files in the `hello-world` repository. Notice that files are the
same as in the GitHub repository online.

One of the underlying principles of Unix, the precursor or Linux, is that
"everything is a file". Not surprising then, that Linux has many commands that
work with files. the `mkdir` command in the figure creates a new directory
named `labs`, and the `mv` command [moves](https://man7.org/linux/man-pages/man1/mv.1.html) the `hello-world` directory and its contents into `labs`.
Finally, `ls -lR` commands means "list the contents of `.` recursively using
the long (detailed) format.

To compile our first program, type `cd labs/hello-world`:

![build it](./images/compile.png)

The build command is `g++ -o hello main.cpp` which compiles the C++ code in
`main.cpp` and places the binary executable in `hello`. When we execute the
binary by typing `./hello` we get the "Hello, World!" output we expect.

The figure demonstrates some other useful tools. For example, `file hello`
shows information about what the file contains, and `which g++` shows the
path to the compiler.

## Multi-file Compilation

For the next step, add the following two files:

**hello.h**
```
#include <string>

std::string hello(const char*);
```

**hello.cpp**
```
#include "hello.h"

std::string hello(const char* name) {
    return std::string("Hello, ") + name;
}
```

Now use your editor to change `main.cpp` to call `hello`:

**main.cpp**
```
#include <stream>

#include "hello.h"

int main(int argc, const char* argv[]) {
    if (argc < 2)
        return 1;

    std::cout << hello(argv[1]) << std::endl;

    return 0;
}
```

The arguments to `main`, `argc` and `argv`, contain the number of command line
parameters and their contents, respectively.
Every program always has at least one command line parameter - itself.
This program checks that there are at least two command line parameters, and
then calls our `hello` subroutine with the second one.
The include file, `hello.h`, defines the *API* between `main` and `hello`.
The terminal capture below illustrates how to build and run the program:

![multiple file compile](./images/compile-multiple.png)

The program is built in two steps: first compile the source into object files
(`g++ -c *.cpp`); then *link* the object files into a binary executable
(`g++ -o hello main.o hello.o`).

When the program is run with no arguments, it doesn't print anything.
To see what `main` returned we use `echo $?`, which is a shell command that
prints the return value of the last program that ran. When a second command
line argument is provided, the program prints the string returned by `hello`
and returns `0`.

## Makefiles

Now that there are three files, the program needs to be recompiled if any of
them changes. `make` is a tool that tracks dependencies and file modification
times and recompiles the program for you.
Here is a simple `Makefile` for our program:

**Makefile**
```
CXX = g++

all: hello

main.o: hello.h
hello.o: hello.h

hello: main.o hello.o
	$(CXX) -o hello main.o hello.o

.PHONY: clean
clean:
	-rm -f hello main.o hello.o
```

The `CXX` line tells make to use `g++` instead of the default C++ compiler.
All the rest of the lines with colons in them are *dependency rules*.
For example, both `main.o` and `hello.o` depend on `hello.h` (`make` already
knows that an object file depends on its source file). Similarly, `hello`
depends on both object files, and if either changes the rule on the next
line says how to recompile the program. As you can see, `clean` is a bit
special because it has no dependencies. The `.PHONY` rule tells `make` to
treat `clean` specially.
The terminal session below shows `make` in action:

![make](./images/make.png)

`touch` is a Unix command that changes the last modified time of a file.
`make` is a powerful and useful tool. You can learn more about it
at [gnu.org](https://www.gnu.org/software/make/manual/).

## Finishing up

The goal of this lab is to get you setup to accept, implement, and submit, all
the rest of the assignments in MCTR 294. At this point you should have all the
tools installed, and we have used some of them to build a sample program and
`Makefile`. All that remains is to submit your work, as shown in the terminal
session below:

![commit](./images/commit.png)

Remember that we started off by accepting and downloading a repository from
GitHub. The `git status` command shows what we have changed: we modified
`main.cpp`, and we added the 3 files `hello.cpp`, `hello.h`, and `Makefile`.
These files are marked as *Untracked* by git because they are not officially
part of the repository. We use the `git add` command to tell git that we want
to keep the changes we made. `git commit` bundles the changes into a signed
database record, so that we can track the changes and move them around.

The `git config` commands are only needed once. You will probably have to
execute these commands if this is the first time you're using git.
Once the commit has been made, we upload it to GitHub:

![push](./images/push.png)

Once you push your commits you can confirm that they show up in the GitHub
repository.

Congratulations! You are now ready to program!
