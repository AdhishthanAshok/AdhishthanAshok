Linux, **WSL**, Ubuntu & Docker — let's understand everything from zero 🐧

First, I want you to forget the technical definitions you've probably seen on Google.

I don't want you to just memorise:

- Linux is an operating system.
- Ubuntu is a distribution.
- **WSL** is a subsystem.
- Docker is a containerisation platform.

Because honestly, these definitions don't help you feel what is happening.

Instead, let's build a mental picture. Imagine you're sitting in front of your Windows laptop. You open VS Code, write some Python code, run a terminal, install packages, and eventually want to build a real-world application.

Now questions start appearing:

- Why do developers use Linux?
- Why can't they just use Windows?
- Why does Ubuntu exist?
- Why do people install Ubuntu inside Windows?
- Why is Docker needed if Ubuntu already exists?
- Why are there so many Linux distributions?

We'll answer all of these, starting from the very beginning.

## First, understand what an operating system actually is

Imagine your laptop is a house.

» Laptop M.2 **SSD** Compatibility List

laptopmedia.com ([https://laptopmedia.com/laptop-m-2-ngff-ssd-compatibility-list/?utm_source=chatgpt.com](https://laptopmedia.com/laptop-m-2-ngff-ssd-compatibility-list/?utm_source=chatgpt.com))

Inside your laptop, you have:

- **CPU** — the brain that performs calculations.
- **RAM** — temporary working memory.
- **SSD** — permanent storage.
- Keyboard, mouse, screen, speakers, Wi-Fi, etc.

Now imagine you want to write a Python program.

Your program needs to:

- Use the **CPU**.
- Store information in **RAM**.
- Read and write files.
- Display something on the screen.
- Maybe connect to the internet.

But your Python program doesn't know how to directly manage every piece of hardware.

That's where an operating system (OS) comes in.

Think of the operating system as a manager

Your applications

Chrome · VS Code · Python · Games

### Operating System

Manages resources and communicates with hardware

Hardware

**CPU** · **RAM** · **SSD** · Screen · Keyboard · Network

Without an operating system, applications would have to manage hardware themselves. That would be incredibly difficult.

The OS handles things like:

- Process management: Which program gets **CPU** time?
- Memory management: How much **RAM** does each program get?
- File management: Where are files stored?
- Device management: How does your keyboard communicate with your computer?
- Security: Which application or user can access what?

So, an operating system is the software layer that manages your computer's resources and provides an environment for applications to run.

Examples:

- Windows
- Linux
- macOS

## What exactly is Linux?

AI code review is the new normal for Linux 7.2

betanews.com ([https://betanews.com/article/linux-7-2-rc7-ai-review-new-normal/?utm_source=chatgpt.com](https://betanews.com/article/linux-7-2-rc7-ai-review-new-normal/?utm_source=chatgpt.com))

Linux is a fascinating story.

In **1991**, Linus Torvalds created the Linux kernel.

But wait.

What is a kernel?

The kernel is the core part of an operating system.

Think of the OS as a complete restaurant:

- Kernel = Kitchen manager.
- Applications = Customers ordering food.
- Hardware = Kitchen equipment.
- Other system software = Staff, menus and services.

The kernel coordinates how software interacts with hardware.

Technically, the Linux kernel handles:

- **CPU** scheduling.
- Memory management.
- Hardware drivers.
- Process management.
- Filesystems.
- Networking.

But here's an important distinction:

Linux technically refers to the kernel, not necessarily the entire operating system.

When people say they're using Linux, they usually mean a complete operating system built around the Linux kernel.

That brings us to distributions.

## What are Linux distributions (distros)?

Remember: Linux is the kernel.

But a kernel alone isn't enough to give you a complete, comfortable computer experience.

You also need:

- A shell to interact with the computer.
- Utilities to perform tasks.
- A package manager to install software.
- System libraries.
- System services.
- Sometimes a desktop environment.

So people started packaging the Linux kernel with all these other components into complete operating systems.

These packages are called Linux distributions, or simply distros.

Imagine Linux is a basic recipe, and different chefs create their own complete dishes using it.

Same underlying kernel concept, but different choices of:

- Software.
- Design.
- Package management.
- Default configurations.
- Security policies.
- Intended users.

Install Ubuntu Desktop | Ubuntu

Ubuntu

Beginner-friendly, popular for development, servers and cloud computing.

Debial 13 *Trixie* Lands with **RISC**-V Support — But Prepares to Drop a Few Other Architectures - Hackster.io

Debian

Known for stability and a strong commitment to free software.

How to get started with Linux: A beginner’s guide | PCWorld

Fedora

Often adopts newer technologies and software.

File:Arch Linux screenshot, 12.06.**2024**.png - Wikimedia Commons

### Arch Linux

Highly customisable; expects users to configure much of their system.

Here's the relationship:

Linux kernel

The core shared technology

Different distributions package it differently

Ubuntu

Complete Linux system

Debian

Complete Linux system

Fedora

Complete Linux system

Arch

Complete Linux system

A very important point: Ubuntu is not a competitor to Linux. Ubuntu is a Linux distribution. It uses the Linux kernel.

## Okay, then what is Ubuntu?

Linux Desktop Basics and History – Ubuntu Docs!

ubuntudocs.com ([https://[www.ubuntudocs.com/bdesktop/?utm_source=chatgpt.com](https://www.ubuntudocs.com/bdesktop/?utm_source=chatgpt.com](https://www.ubuntudocs.com/bdesktop/?utm_source=chatgpt.com](https://www.ubuntudocs.com/bdesktop/?utm_source=chatgpt.com)))

Ubuntu is a complete operating system based on the Linux kernel, maintained by a company called Canonical.

Think of it this way:

- Linux = The core engine.
- Ubuntu = A complete car built around that engine, with other systems and features.

Ubuntu provides a ready-to-use Linux environment.

It gives you:

- A filesystem.
- A terminal.
- A shell called Bash.
- Software installation tools.
- Networking.
- User accounts and permissions.
- System libraries and utilities.

What does Ubuntu look like in practice?

Let's say you open Ubuntu's terminal.

You might see:

bash

username@computer:~$

Now you can type:

bash

pwd

It tells you your current directory.

bash

ls

Shows files and folders.

bash

mkdir my-project

Creates a folder.

bash

sudo apt update

Refreshes the available software package information.

bash

sudo apt install python3

Installs Python 3 using Ubuntu's package manager.

Notice something?

You're interacting with a computer through commands rather than clicking everything.

That is one of the most important experiences of Linux.

## What is a terminal? What is Bash? Why do developers use commands?

These three terms often get mixed up.

Let's separate them.

Create Tabby extension with Language Server Protocol | Tabby AI coding assistant

tabbyml.com ([https://[www.tabbyml.com/blog/create-tabby-extension-with-language-server-protocol?utm_source=chatgpt.com](https://www.tabbyml.com/blog/create-tabby-extension-with-language-server-protocol?utm_source=chatgpt.com](https://www.tabbyml.com/blog/create-tabby-extension-with-language-server-protocol?utm_source=chatgpt.com](https://www.tabbyml.com/blog/create-tabby-extension-with-language-server-protocol?utm_source=chatgpt.com)))

Terminal: The application/window where you type commands and see their output.

Shell: The program that understands your commands and communicates with the operating system.

Bash: One popular shell used on Linux.

For example:

bash

mkdir college-project cd college-project touch main.py

What happened?

1. mkdir created a folder.
2. cd moved you inside that folder.
3. touch created a file.

You just instructed the computer to perform three operations.

Windows also has terminals!

For example:

- Command Prompt (**CMD**).
- PowerShell.
- Windows Terminal.

Linux isn't special because it has a terminal. Windows has one too.

The difference is that Linux development environments commonly use Bash and a large collection of Unix-style command-line tools.

And many production servers use Linux, so learning these commands helps developers work in environments similar to those servers.

## Now the big question: What is WSL?

This is where everything starts connecting.

Imagine your laptop currently runs Windows.

Announcing the first Insider Preview for Windows 11 | Windows Insider Blog

blogs.windows.com ([https://blogs.windows.com/windows-insider/**2021**/06/28/announcing-the-first-insider-preview-for-windows-11/?utm_source=chatgpt.com](https://blogs.windows.com/windows-insider/**2021**/06/28/announcing-the-first-insider-preview-for-windows-11/?utm_source=chatgpt.com))

You love Windows because:

- You use VS Code.
- You browse using Chrome.
- You watch videos.
- You use your normal applications.
- You don't want to replace your operating system.

But you're learning development, and you discover that many tools, tutorials, servers and deployment environments are Linux-oriented.

Now you have a problem.

You want Linux capabilities, but you don't want to leave Windows.

Microsoft created **WSL** to solve this problem.

**WSL** stands for Windows Subsystem for Linux.

It allows you to run a Linux environment directly alongside Windows.

Read that again.

You don't have to uninstall Windows.

You don't have to turn your laptop into a Linux-only machine.

You can have both.

Your laptop with **WSL** 2

Your Windows computer

Windows apps

Chrome, VS Code, Excel

**WSL** 2

Linux environment

Linux kernel (inside a lightweight managed VM)

Ubuntu runs on top of this Linux environment

Windows manages the underlying **WSL** 2 virtual machine and integrates it with your desktop.

One technical detail: **WSL** has two versions.

- **WSL** 1: Translates Linux system calls into Windows system calls.
- **WSL** 2: Uses a real Linux kernel inside a lightweight virtual machine.

**WSL** 2 is the default for new installations today.

So when you install Ubuntu using **WSL** 2, you're getting a Linux environment running inside your Windows computer, not replacing Windows.

### Microsoft Learn

+1

What actually happens when you open Ubuntu?

Let's say you:

## Turn on your Windows laptop.

## Search for Ubuntu in the Start menu. ## Click Ubuntu.

A terminal opens.

You see something like:

bash

yourname@**DESKTOP**:~$

Now you're inside your Ubuntu environment.

Try:

bash

uname -a

This displays information about the Linux kernel.

Try:

bash

cat /etc/os-release

This displays information about your distribution.

Try:

bash

pwd

This displays your current location in the Linux filesystem.

You are still using the same physical laptop, but now you are interacting with a Linux environment.

That's **WSL**.

## Finally, what is Docker?

This is probably the most important piece to understand after Linux and **WSL**.

Let's imagine you're building a web application.

Your application needs:

- Python 3.12.
- Django.
- PostgreSQL database.
- Some additional Python libraries.

You install everything on your laptop.

Your application works perfectly.

Now you send the project to your friend.

Your friend installs it, runs it, and gets:

text

ModuleNotFoundError

Or perhaps:

text

Database connection failed

Why?

Because your friend's computer has:

- A different Python version.
- A different PostgreSQL version.
- Different dependencies.
- Different configurations.

Your application depends on its environment.

This is one of the biggest problems in software development.

Docker helps solve this problem.

New **DDEV** Docker Providers for macOS | **DDEV**

ddev.com ([https://ddev.com/blog/docker-providers/?utm_source=chatgpt.com](https://ddev.com/blog/docker-providers/?utm_source=chatgpt.com))

Docker lets you package an application and its required dependencies into an isolated environment called a container.

Think of a container as a small, separate workspace for your application.

It contains the files, runtime, libraries and configuration needed to run that application.

Understand Docker with a real-life analogy

Imagine you're moving to another city.

You have:

- Clothes.
- Books.
- A laptop.
- Kitchen items.
- Everything you need.

Instead of asking the new city to provide all these things, you pack them into a box and take them with you.

Docker does something similar for software.

You package the things your application needs, and then run that package in a container.

The Docker ecosystem

Dockerfile

The recipe that describes how to build your application environment.

### Docker Image

The packaged, read-only template containing your application and its dependencies.

### Docker Container

A running instance created from that image.

Three words you absolutely must understand:

- Dockerfile

A Dockerfile is like a recipe.

For example:

dockerfile

**FROM** python:3.12

**WORKDIR** /app

**COPY** requirements.txt .

**RUN** pip install -r requirements.txt

**COPY** . .

**CMD** [*python*, *app.py*]

This tells Docker:

- Start with an environment containing Python 3.12.
- Create a working directory.
- Copy the dependency list.
- Install dependencies.
- Copy application files.
- Run the application.

- Docker image

Docker reads the Dockerfile and builds an image.

Think of it as a prepared package.

The image isn't your running application. It's the template from which containers are created.

- Docker container

When you run an image, Docker creates a container.

For example:

bash

docker run python:3.12

This asks Docker to create and run a container from that image.

You can create multiple containers from one image.

This is useful because containers are isolated from each other. One application can use Python 3.12 while another uses a different version, without forcing both projects to use the same Python installation.

### Docker Docs

+2

But wait: Does a Docker container contain Linux?

Here's a subtle but extremely important concept.

A Linux container is **NOT** a complete virtual machine.

It does not normally have its own Linux kernel.

Instead, Linux containers share the host's Linux kernel while having isolated processes and filesystems.

This is why containers are generally lighter than virtual machines.

On Windows, Docker Desktop typically uses **WSL** 2 to provide the Linux kernel needed for Linux containers.

So now you can see why Linux, **WSL**, Ubuntu and Docker are connected!

## How are Linux, WSL, Ubuntu and Docker connected?

Let's put everything together.

The complete relationship

Your physical laptop

Windows 11

Your main operating system

**WSL** 2

Runs a lightweight managed Linux VM

Linux kernel

The core of the Linux environment

Ubuntu

A Linux distribution using that kernel

### Docker Engine

Uses the Linux environment to run Linux containers.

Container 1

Python backend

Container 2

PostgreSQL database

Container 3

Node.js frontend

Conceptual architecture. Docker Desktop manages its integration with **WSL** 2; you don't necessarily install every component manually in this exact order.

Notice that each technology solves a different problem:

Technology | Problem it solves Linux | Provides an operating system environment Distribution | Provides a complete usable Linux system Ubuntu | One particular Linux distribution **WSL** | Lets you run Linux alongside Windows Docker | Packages and runs isolated applications

They aren't alternatives to one another.

They work at different layers.

## What if WSL didn't exist? Would you have to use Linux instead of Windows?

No! There are several ways to use Linux.

Let's explore them because this is where you really understand why **WSL** exists.

**2562** 1.**2525**

Option 1: Use Windows only

Install Python, Node.js, VS Code and other tools directly on Windows.

You can absolutely develop applications this way.

대학생이 리눅스 우분투를 2년간 써보면서 (Ubuntu 22.04) — 쓰기 전에 생각하자

Option 2: Install Linux directly

Replace Windows with Ubuntu, for example.

Your laptop boots directly into Linux. Windows is no longer your main OS.

VirtualBox – How To Install Ubuntu as Virtual Machine on Windows 10 Host - TehnoBlog.org

Option 3: Use a virtual machine

Install software such as VirtualBox, create a virtual computer, and install Ubuntu inside it.

You can run Windows and Linux simultaneously, but you manage a more traditional VM.

Troubleshooting Read-Only Fallback Error in **WSL** (Windows Subsystem for Linux) - ToolsLib Blog

Option 4: Use **WSL**

Keep Windows and run Ubuntu alongside it.

This is often a convenient development setup.

Why not just develop everything on Windows?

You absolutely can.

But consider this real-world situation.

You write a backend application on Windows.

It works perfectly.

Then you deploy it to a cloud server running Linux.

Suddenly, you might encounter problems:

- File paths behave differently.
- Some commands don't exist.
- File permissions work differently.
- Shell scripts behave differently.
- Certain libraries expect Linux-specific behaviour.

Windows and Linux have different operating system interfaces and conventions.

**WSL** lets you develop using a Linux environment while keeping Windows as your main desktop.

This makes your development environment more similar to many Linux production servers.

### Microsoft Learn

+1

## Windows vs Linux — what is the actual difference?

Let's go deeper than saying one has a Start menu and another has a terminal.

Concept | Windows | Linux Developer | Microsoft | Open-source community and contributors Source code | Mostly proprietary | Open source kernel Filesystem | **NTFS** commonly | ext4, **XFS**, Btrfs, etc. Common shell | PowerShell | Bash Software installation | **EXE**, **MSI**, Store, winget | Package managers like **APT** File paths | C:\Users\... | /home/... Permissions | Windows security model | Unix-style permissions and ownership Customisation | More controlled | Often highly customisable Server usage | Common | Extremely common

- Filesystem differences

In Windows, you might see:

text

C:\
    Users\
    YourName\
    Desktop\
    Documents\
    Downloads\

In Ubuntu:

text

/
    home/
    yourname/
    Documents/
    Downloads/
    etc/
    usr/
    var/
    bin/

Linux has a different filesystem structure.

Some important directories:

- /home — personal user directories.
- /etc — system configuration files.
- /bin — essential commands (often merged into /usr/bin).
- /var — variable data such as logs.
- /tmp — temporary files.

- Installing software

On Windows, you might download a Python installer, open it, click Next, Next, Finish.

On Ubuntu:

bash

sudo apt update sudo apt install python3

**APT** is Ubuntu's package manager.

A package manager helps you install, update and remove software while managing dependencies.

- Permissions

In Linux, you might encounter:

bash

chmod chown sudo

These deal with permissions, ownership and administrative privileges.

For example:

bash

sudo apt update

Here, sudo runs the command with elevated privileges.

It's similar in purpose to running an application as administrator in Windows, although the underlying permission models differ.

- Case sensitivity

In a typical Linux filesystem:

text

Hello.txt hello.txt

These can be two different files.

On a typical Windows **NTFS** setup, filenames are case-preserving but case-insensitive by default.

These seemingly small differences matter when writing applications that will run on Linux servers.

## One more fundamental: Virtual Machine vs Container

This distinction will make Docker much easier to understand.

Imagine you have one physical laptop.

You want to run three different applications, each in its own environment.

There are two approaches.

Virtual Machine (VM)

A virtual machine behaves like a separate computer.

It has:

- Its own virtual hardware.
- Its own operating system.
- Its own kernel.
- Its own applications.

How to create a virtual machine - **IONOS** CA

ionos.ca ([https://[www.ionos.ca/digitalguide/server/know-how/virtual-machines/?utm_source=chatgpt.com](https://www.ionos.ca/digitalguide/server/know-how/virtual-machines/?utm_source=chatgpt.com](https://www.ionos.ca/digitalguide/server/know-how/virtual-machines/?utm_source=chatgpt.com](https://www.ionos.ca/digitalguide/server/know-how/virtual-machines/?utm_source=chatgpt.com)))

For example:

Your Windows laptop runs VirtualBox, and inside VirtualBox you install Ubuntu.

You now have Windows and a complete Ubuntu operating system running simultaneously.

Docker container

A container is more lightweight.

It doesn't need a complete separate operating system kernel. It shares the host's kernel and isolates the application's processes, filesystem and other resources.

Bitovi Academy - What is Docker

bitovi.com ([https://[www.bitovi.com/academy/learn-docker/what-is-docker.html?utm_source=chatgpt.com](https://www.bitovi.com/academy/learn-docker/what-is-docker.html?utm_source=chatgpt.com](https://www.bitovi.com/academy/learn-docker/what-is-docker.html?utm_source=chatgpt.com](https://www.bitovi.com/academy/learn-docker/what-is-docker.html?utm_source=chatgpt.com)))

Virtual machine | Docker container Has its own kernel | Shares host kernel Runs a complete guest OS | Runs isolated processes Generally heavier | Generally lighter Boots an OS | Starts an application process Stronger isolation boundary | Process-level isolation

One important clarification: containers aren't simply mini virtual machines. They are isolated processes. They can have their own filesystem that looks like an operating system, but that doesn't mean they have their own kernel.

### Docker Docs

+1

## Let's imagine you're building an actual application

Now I want you to visualise a complete development workflow.

Suppose you're building a website with:

- React for the frontend.
- Python for the backend.
- PostgreSQL for the database.

Here's what happens.

A developer's everyday workflow

## You turn on your laptop.

Windows starts. You open VS Code. ## You open Ubuntu using WSL. Now you have a Linux terminal available. ## You create your project. bash mkdir my-website cd my-website ## You write your application. You use VS Code to write Python and React code. Your files can live in your Linux filesystem. ## You use Docker. You create containers for your backend and PostgreSQL database. ## Your application runs. Your browser, running on Windows, can access your locally running application. ## You deploy your application. You can deploy your packaged application to a Linux-based cloud server.

This is why you see developers using all four technologies together.

They're solving four different problems in the same workflow.

## Some fundamental terms you should know next

Before you start using Linux, I want you to recognise these terms.

Term | Meaning Kernel | Core of the operating system OS | Software managing computer hardware and applications Distro | A complete operating system built around a kernel Shell | Program that interprets commands Terminal | Interface where you interact with a shell Bash | A popular Linux shell **CLI** | Command Line Interface **GUI** | Graphical User Interface Filesystem | How files and directories are organised Package | Software distributed for installation Package manager | Installs and manages software Process | A running instance of a program Virtualisation | Creating virtual computing environments Container | An isolated application process Image | Template used to create containers Dockerfile | Instructions to build a Docker image Host | The machine/environment providing resources Guest | An OS running inside a virtual machine

## Let's test whether you've actually understood it

Don't worry about getting everything right. Try answering these mentally.

Fundamentals quiz

0/6 answered

## Linux is technically what?

A programming language

A kernel

A terminal

A Docker tool

## Ubuntu is...

A Windows application

A programming language

A Linux distribution

A container

## Why do we use WSL?

To replace Windows

To run a Linux environment alongside Windows

To create websites

To install Docker images

## What does Docker primarily help us do?

Create a new operating system

### Replace Linux

Package and run applications in isolated containers

Write Python code

## Does a normal Linux Docker container have its own kernel?

Yes, always

No, it shares the host Linux kernel

It uses the Windows kernel directly

It has no operating system files

## Can you use Ubuntu without uninstalling Windows?

No

Yes, using **WSL**

Only using dual boot

Only if you buy another laptop

 Check my answers

## What I recommend you actually do now

Don't immediately jump into Docker.

First, get comfortable with the Linux environment. Understanding the layers will make Docker much easier later.

Here's a learning sequence:

Your learning roadmap

## Stage 1 — Understand Linux

    Learn:
    - Files and directories.
    - Terminal and Bash.
    - Commands: pwd, ls, cd, mkdir, touch, cat.
    - Absolute vs relative paths.
## Stage 2 — Understand how Linux works
    Learn:
    - Filesystem structure.
    - Users and permissions.
    - Processes.
    - Environment variables.
    - sudo.
    - Package managers and **APT**.
## Stage 3 — Understand WSL and Ubuntu
    Learn:
    - How **WSL** works.
    - How Windows and Linux access files.
    - How to use VS Code with **WSL**.
    - How to install development tools.
## Stage 4 — Understand Docker
    Learn:
    - Images and containers.
    - Dockerfiles.
    - Ports and networking.
    - Volumes.
    - Docker Compose.
## Stage 5 — Build something
   Build a small Python backend with a PostgreSQL database using Docker.

Official resources worth keeping

These are good references to return to while learning:

- Linux Kernel — About Linux ([https://[www.kernel.org/linux.html?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com](https://www.kernel.org/linux.html?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com](https://www.kernel.org/linux.html?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com](https://www.kernel.org/linux.html?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com))): Understand the kernel.
- Microsoft — What is **WSL**? ([https://learn.microsoft.com/windows/wsl/about?utm_source=chatgpt.com](https://learn.microsoft.com/windows/wsl/about?utm_source=chatgpt.com)): Understand **WSL** architecture.
- Microsoft — Install **WSL** ([https://learn.microsoft.com/windows/wsl/install?utm_source=chatgpt.com](https://learn.microsoft.com/windows/wsl/install?utm_source=chatgpt.com)): Install and configure Ubuntu.
- Docker — What is a container? ([https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/?utm_source=chatgpt.com](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/?utm_source=chatgpt.com)): Understand containers.
- Docker — Beginner learning path ([https://docs.docker.com/learn/paths/get-started-with-docker-containers/?utm_source=chatgpt.com](https://docs.docker.com/learn/paths/get-started-with-docker-containers/?utm_source=chatgpt.com)): Start using Docker.

The one picture I want you to remember

Everything in one sentence

- Linux is the kernel.
- Ubuntu is a complete operating system built around Linux.
- **WSL** allows that Linux environment to run alongside Windows.
- Docker packages applications into isolated containers so they can run consistently across environments.

And one last thing:

You do not need Linux instead of Windows. You can use Linux through **WSL** while continuing to use Windows normally.

That's the beauty of this setup.

My suggestion: let's make this practical rather than learning **100** definitions. We can take your actual Windows laptop, install Ubuntu through **WSL**, open its terminal, create your first Linux folder, and understand every command as you execute it. That's when these concepts will really click.
