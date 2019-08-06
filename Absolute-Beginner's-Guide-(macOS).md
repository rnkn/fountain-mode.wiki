What is Emacs?
--------------

Emacs is a text editor. But it's much more than that. Its core is
written in C, but most of its functionality is written is Emacs Lisp, a
programming language for which Emacs is the interpreter, meaning that
Emacs can effectively edit itself.

Emacs comes preinstalled in macOS, just open Terminal.app and run:

    emacs
    
To get a feel for it, run the interactive tutorial by pressing
`C-h t` (control-H then T).

Unfortunately, the version of GNU Emacs that ships with macOS is very old
and will not run Fountain Mode, so you'll need to install the latest
version of Emacs to get the goods.

Navigating the Command Line (Terminal.app)
------------------------------------------

In order to install Emacs _the right way_ you should install it with
[Homebrew], which requires some basic copy/paste on the command line
(Terminal.app). For those who have never worked on the command line, it
may seem like a scary backdoor into the inner workings of your Mac
where one wrong command could erase all your data. While
it's true that the `rm` command really does _permanently erase_ files,
you can chill, because you can probably skip this step without a hitch.

However, given that this guide is for the Absolute Beginner, I'm recommending
familiarizing yourself by reading the [Command Line Primer] section of
Apple's _Shell Scripting Primer_.

If you don't like reading, there are plenty of YouTube video tutorials
to get your toes wet. The best I've found is
[this teenager's series][video].

[command line primer]: https://developer.apple.com/library/mac/documentation/OpenSource/Conceptual/ShellScripting/CommandLInePrimer/CommandLine.html "Command Line Primer"
[video]: http://youtu.be/24Vn7DPXclA "Terminal Lesson 1"

Installing Homebrew
-------------------

[Homebrew] is a package manager for macOS, which facilitates installing and
upgrading various software goodies. Think of it like the Mac App Store
for open source software.

To install Homebrew, paste the following into Terminal:

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

In order to build software, Homebrew requires Apple's Command Line
Tools, which will install automatically if you're running a recent
version of macOS. (If this doesn't work, see below.)

Run `brew doctor` to check if your system is ready to build software. It
might complain that `/usr/bin` comes before `/usr/local/bin` in your
path, but you should get a helpful command to fix that:

    echo export PATH="/usr/local/bin:$PATH" >> ~/.bash_profile

**For Older Versions of macOS**

If Command Line Tools did not install automatically, paste the following into Terminal:

    xcode-select --install

**For Even Older Versions of macOS (We're Talking Ancient)**

If the above method did not work,
download the latest Command Line Tools from
https://developer.apple.com/downloads/more/

[homebrew]: http://brew.sh "Homebrew"

Installing Cocoa Emacs with Homebrew
------------------------------------

In order to have Emacs run just like every other macOS app, paste the
following:

    brew install emacs --cocoa

Emacs will download and build automatically. The `--cocoa` flag is to build a
regular Emacs.app. If you're happy running Emacs inside Terminal.app, you can
just run:

    brew install emacs
    
You may see a note about installing "a better-supported Cocoa version" but this
is garbage and you should ignore it. The vanilla version works best.

Adding MELPA-stable
-------------------

Now that you have Emacs up and running and have familiarized yourself
with the basics. Don't worry if you're overwhelmed, it takes years to
get a handle on the immense power of Emacs...
no one really knows the full extent of this power.

You can add
[MELPA-stable] (or: Milkypostman's Emacs Lisp Package Archive).

    M-x customize-variable RET package-archives

(This means hold option, type X, then type
"customize-variable", then type return, then type "package-archives").

Insert a new element named `melpa-stable` with the URL
`http://stable.melpa.org/packages/`. Save for future sessions.

[melpa-stable]: http://stable.melpa.org "MELPA"

Simple Install
—————————————-

You can install a prebuilt, modern version, no muss, no fuss, works like a launchable Mac app while still retaining maximal emacs behavior from: https://emacsformacosx.com Then install fountain-mode package as below. Package repositories are already set up for you.

Installing Fountain Mode
------------------------

It's easy enough to install Fountain Mode via the package list, or you can
install directly with:

    M-x package-install RET fountain-mode

You're done!

Open a `*.fountain` file, or switch to Fountain Mode with the current buffer by
typing:

    M-x fountain-mode

You might also like...
----------------------

[Olivetti] is a minor mode I created for a nice writing environment.
You set a desired text body width to automatically resize window margins
to keep the text comfortably in the middle of the window. Also,
optionally hide the mode-line. Install Olivetti with:

    M-x package-install RET olivetii

You can turn on Olivetti every time you start Fountain Mode by adding
the hook `turn-on-olivetti-mode`, in which case you can remove the
default `turn-on-visual-line-mode` since Olivetti does this.

This functionality was initially built in to Fountain Mode, but I found
it useful in other modes, hence Olivetti was born!

[olivetti]: https://github.com/rnkn/olivetti "Olivetti"