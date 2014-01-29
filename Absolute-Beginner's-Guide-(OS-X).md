What is Emacs?
==============

At its core, Emacs is a text editor. But it's much more than that. Its core is written in C, but most of its functionality is written is Emacs Lisp, a programming language for which Emacs is the interpreter, meaning that Emacs can effectively edit itself.

Emacs comes preinstalled in Mac OS X, just open Terminal.app and run `emacs`. To get a feel for it, run the interactive tutorial by pressing `control-h t`.

Unfortunately, the version of GNU Emacs that ships with OS X is very old and will not run Fountain Mode, so you'll need to install the latest version of Emacs to get the goods.

Installing Emacs
================

There are two ways to install Emacs: the easy way and the right way. The easy way will get you up and running fastest, but your installation will be difficult to keep up-to-date; the right way will seem a little harder, but you will easily be able to update or remove Emacs (as well as a host of other software).

If you'd prefer the easiest possible route, skip forward to **Installing Emacs the Easy Way**. Otherwise, keep reading.

Installing Emacs the Right Way
------------------------------

This method will walk you through the following steps:

1. Installing Homebrew
2. Installing Emacs
3. Adding [MELPA][] to Emacs
4. Install Fountain Mode

Navigating the Command Line (Terminal.app)
------------------------------------------

In order to install Emacs _the right way_ you should install it with Homebrew, which requires some basic copy/paste on in the command line (Terminal.app). For those who have never worked on the command line, Terminal.app seems like a scary backdoor into the inner workings of your Mac, where one wrong command could permanently erase all your data. While it's true that the `rm` command really does _permanently erase_ files, the shell needn't be scary.

Given that this guide is for the Absolute Beginner, I'm recommending familiarizing yourself by reading the [Before You Begin][] section of the Apple _Shell Scripting Primer_ and the appendix item [Command Line Primer][].

If you don't like reading, there are plenty of YouTube video tutorials to get your feet wet. The best I've found is [this teenager's][video] series.

[Before You Begin]: https://developer.apple.com/library/mac/documentation/OpenSource/Conceptual/ShellScripting/BeforeYouBegin/BeforeYouBegin.html "Before You Begin"
[Command Line Primer]: https://developer.apple.com/library/mac/documentation/OpenSource/Conceptual/ShellScripting/CommandLInePrimer/CommandLine.html "Command Line Primer"
[video]: http://youtu.be/24Vn7DPXclA "Terminal Lesson 1"


Installing Homebrew
-------------------

Homebrew is a package manager for OS X, which facilitates installing and upgrading various software goodies. Think of it like the Mac App Store for open source software.

To install Homebrew, follow the instructions at http://brew.sh

In order to build software, Homebrew requires Apple's Command Line Tools. The easiest way to install the Command Line Tools is by entering the following in Terminal.app:

    xcode-select --install

This may not work depending on your version of OS X. If not, download the latest CLT from https://developer.apple.com/downloads/

Run `brew doctor` to check if your system is ready to build software. It will probably complain that `/usr/local/bin` is not in your path. Enter the following:

    sudo nano /etc/paths

You will need to enter your admin password, then the `paths` file will open in nano. You should see the following:

    /usr/bin
    /bin
    /usr/sbin
    /sbin

Add `/usr/local/bin` to the top of that list, so it reads:

    /usr/local/bin
    /usr/bin
    /bin
    /usr/sbin
    /sbin

Exit and save. Restart Terminal.app and rerun `brew doctor`. You should now be ready to brew.

Installing Cocoa Emacs with Homebrew
------------------------------------

In order to have Emacs run just like every other OS X app, enter the following:

    brew install emacs --cocoa

Emacs will download and build automatically. Homebrew will then prompt you to enter:

    brew linkapps

Now you will be able to run Emacs.app from `/Applications/Emacs.app`

Installing Emacs the Easy Way
-----------------------------

Download a prebuilt DMG from http://emacsformacosx.com and install. Emacs.app will be in your `/Applications` folder.

Adding MELPA
------------

Now that you have Emacs up and running and have familiarized yourself with the basics (don't worry, it takes years if not decades to really get a handle on _everything_ that Emacs can do) you can add [MELPA][] (or: Milkypostman's Emacs Lisp Package Archive).

    M-x customize-variable RET package-archives

Insert a new element named `melpa` with the URL `http://melpa.milkbox.net/packages/`. Save for future sessions.

[MELPA]: http://melpa.milkbox.net "MELPA"

Installing Fountain Mode
------------------------

To install Fountain Mode via MELPA:

    M-x package-install RET fountain-mode

You're done! Open a `.fountain` file, enter `M-x fountain-mode` and you'll be using Fountain Mode.
