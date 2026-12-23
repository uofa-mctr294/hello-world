# Setup

## Introduction

Developing, debugging, and running C++ programs requires an entire development
*environment*. There are many tools beyond the compiler itself, and the editor
is a central part of the ecosystem. You will also be working directly with the
operating system on your computer. Because operating systems vary so widely in
their features and HCI (Human Computer Interface), we will be using Ubuntu
Linux in MCTR 294. The remainder of this document steps through the setup
procedure for this course.

## Operating System Setup

If you are already running Linux natively on your computer you may leave it as
is, even if it is not running Ubuntu. You may have to use a different package
manager (e.g. `dnf` or `zypper`) but the tools should work the same once they're
installed. Similarly, if your computer is running MacOS, you can also leave the
OS as is, although installing the tools is less straightforward than on Linux

If your computer is running Windows, you will need to install **WSL** (Windows
Subsystem for Linux). If WSL is not already installed, open `PowerShell` in
*administrator* mode by right-clicking and selecting "Run as administrator":

**PowerShell**
```
wsl --install
```

This command will enable all the underlying features neeeded to run Linux and
install it. Of course, you only need to run this command if WSL is not already
installed on your system.

If you have problems or want to learn more, the official documentation is here:
[https://learn.microsoft.com/en-us/windows/wsl/install](https://learn.microsoft.com/en-us/windows/wsl/install)

## Toolchain Setup

Now that we all have a common baseline, installing the compiler and friends is
straightforward:

**bash**
```
sudo apt update && sudo apt install build-essential gdb
```

`sudo` stands for "super user do", which means the commands will execute with
with *root* or *administrator* priveleges. This is required because the programs
are installed in an area that is normally read-only, so the programs cannot be
accidentally removed or maliciously corrupted. To use `sudo`, you must be in the
`sudo` group, and you must authenticate your actions by providing your password.

## Editor Setup

The editor is where you write your code, and modern editors provide useful
tools like incremental compilation, class heirarchy browsing, and even code
completion. Many editors are part of an Integrated Development Environment
or IDE, and provide `git` access, build tools, and debugging in addition to
the editing files.

You may use whatever editor you like. Popular editors include: `vscode`,
`clion`, `vim`, `emacs`, and `xcode` (on macOS).

Since VS Code (the free version of Visual Studio) is popular, we will just
mention that it is recommended to install VS Code on Windows using this
link: [https://code.visualstudio.com/download](https://code.visualstudio.com/download). Once installed, add the WSL extension so that your Windows program can
access your WSL files. Microsoft provides a thorough
[set of instructions](https://code.visualstudio.com/docs/languages/cpp) if you
are interested in learning more about this editor.

## Github Setup

`git` is a tool for repository management. For software, a repository is a
place where a team of developers can keep and work on the shared files for the
product they are building. While `git` is a set of tools that run on your
computer, *Github* is company that hosts repositories on the web. We are going
to be using Github to host repositories for all the assignments and
solutions in MCTR 294. To manage the repositories, we're going to be using a
second tool named [Classroom 50](https://classroom50.org).

To own and work with repositories you will need to open a personal
[Github](https://github.com) account. You should use your UofA email address,
*not* your personal email address. If you already have a Github account under
your personal email you should open *new* account with your UofA email.

You should already have received an invitation to join the `mctr294-2027`
organization. Once you have created your Github account you can accept the
invitation and register your Github ID (the username that you picked when you
created your Github account).

Once you are registered with Github and Classroom50, you still need to access
your repositories. Since they are private to you, Github requires authentication
to access them. If you intend to do software development beyond this course, it
is probably worthwhile to set up proper SSH keys. If you don't want to manage
keys or tokens you can use the [GitHub CLI](https://cli.github.com)(`gh`),
which manages these things for you.

#### GitHub CLI Setup

For Linux, it is probably best to follow the installation instructions here:
[https://github.com/cli/cli#installation](https://github.com/cli/cli#installation)
Unfortunately, the installation is somewhat involved because you have to setup
*key rings* first. On MacOS it's actually a lot easier:

**MacOS**
```
brew install gh
```

#### Github SSH Keys

The instructions for adding your SSH key to GitHub are here:
[https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

The sample terminal session shows a new SSH key being generated that
was subsequently uploaded and added to GitHub:

![ssh key generation](./images/ssh-key.png)

Notice that the key is placed in the directory `~/.ssh`. In Linux, path names
can be relative or absolute. The absolute path to my home directory is
`/home/rcunrau`. Wherever you are, `.` (or nothion) is the relative pathname of
the current directory. The *print working directory* (`pwd`) command shows the
current directory is my home directory. Linux has two shortcuts to your home
directory: `~` and `$HOME`. The absolute path to `.ssh` is therefore
`/home/rcunrau/.ssh`.

Other fun facts: files prefixed with a `.` (like `.ssh`) are *hidden*, which
means that the *list* command (`ls`) won't show them unless you add the `-a`
(all) argument. `ls -a` will also show the current directory as `.`, and its
parent as `..`. Also, the root of the filesystem is `/`. You can get there
by absolute path (`cd /`) or relative path (`cd ../..`).

