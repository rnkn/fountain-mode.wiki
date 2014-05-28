## What is Emacs?

Emacs is a text editor. But it's much more than that. Its core is written in C, but most of its functionality is written is Emacs Lisp, a programming language for which Emacs is the interpreter, meaning that Emacs can effectively edit itself.

Emacs comes preinstalled in Mac OS X, just open Terminal.app and run `emacs`. To get a feel for it, run the interactive tutorial by pressing `control-h t`.

Unfortunately, the version of GNU Emacs that ships with OS X is very old and will not run Fountain Mode, so you'll need to install the latest version of Emacs to get the goods.

There are two ways to install Emacs: the easy way and the right way. The easy way will get you up and running fastest, but your installation will be difficult to keep up-to-date; the right way will seem a little harder, but you will easily be able to update or remove Emacs (as well as a host of other software).

## Installing Emacs the Easy Way

Download a prebuilt DMG from http://emacsformacosx.com and install. Emacs.app will be in your `/Applications` folder.

## Installing Emacs the Right Way

### Navigating the Command Line (Terminal.app)

In order to install Emacs _the right way_ you should install it with Homebrew, which requires some basic copy/paste on in the command line (Terminal.app). For those who have never worked on the command line, Terminal.app seems like a scary backdoor into the inner workings of your Mac, where one wrong command could permanently erase all your data. While it's true that the `rm` command really does _permanently erase_ files, the shell needn't be scary.

Given that this guide is for the Absolute Beginner, I'm recommending familiarizing yourself by reading the [Command Line Primer][] section of Apple's _Shell Scripting Primer_.

If you don't like reading, there are plenty of YouTube video tutorials to get your feet wet. The best I've found is [this teenager's series][video].

[Command Line Primer]: https://developer.apple.com/library/mac/documentation/OpenSource/Conceptual/ShellScripting/CommandLInePrimer/CommandLine.html "Command Line Primer"
[video]: http://youtu.be/24Vn7DPXclA "Terminal Lesson 1"

### Installing Homebrew

Homebrew is a package manager for OS X, which facilitates installing and upgrading various software goodies. Think of it like the Mac App Store for open source software.

To install Homebrew, follow the instructions at the bottom of [Homebrew's homepage][homebrew].

In order to build software, Homebrew requires Apple's Command Line Tools, which will install automatically if you're running a recent version of OS X. If not, enter the following at the console:

    xcode-select --install

If you have an even older version of OS X, this may not work. If this is the case, download the latest Command Line Tools from https://developer.apple.com/downloads/

Run `brew doctor` to check if your system is ready to build software. If it complains that `/usr/local/bin` is not in your path. Enter the following:

    sudo emacs /etc/paths

You will need to enter your admin password, then the `paths` file will open in Emacs. This is the older, built-in version of Emacs with which you've already familiarised yourself.

You should see the following:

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

Type `control-X control-S` to save, then `control-X control-C` to close Emacs. Restart Terminal.app and rerun `brew doctor`. You should now be ready to brew.

[homebrew]: http://brew.sh "Homebrew"

### Installing Cocoa Emacs with Homebrew

In order to have Emacs run just like every other OS X app, enter the following:

    brew install emacs --cocoa --srgb

Emacs will download and build automatically. The `cocoa` flag is to build a regular Emacs.app, the `srgb` flag is to use pretty colours. Homebrew will then prompt you to enter:

    brew linkapps

Now you will be able to run Emacs.app from `/Applications/Emacs.app`


## Adding MELPA

Now that you have Emacs up and running and have familiarized yourself with the basics (don't worry, it takes years if not decades to really get a handle on _everything_ that Emacs can do) you can add [MELPA][] (or: Milkypostman's Emacs Lisp Package Archive).

    M-x customize-variable RET package-archives

Insert a new element named `melpa` with the URL `http://melpa.milkbox.net/packages/`. Save for future sessions.

[MELPA]: http://melpa.milkbox.net "MELPA"

## Installing Fountain Mode

To install Fountain Mode via MELPA:

    M-x package-install RET fountain-mode

You're done! To switch to Fountain Mode:

    M-x fountain-mode