The Fountain syntax specification maintained by Stu Maschwitz and John
August is available at <http://fountain.io/syntax/>. The following
details additions to that specification specific to Fountain Mode.

### Scene Numbers

Support forthcoming.

### Dual Dialog

Support forthcoming.

### Multiple Blank Lines

Multiple blank lines will never be exported. Consider the following:

    Gary struggles to finish tying his tie.
    
    LOUISE
    Here, turn around...

    /* GARY
    I can do it. */
    
    She straightens his tie and tidies his shirt.

I've commented out Gary's line because I'm not sure if I want to keep
it, maybe the next pass I'll delete it, but what I certainly *don't*
want is to export two blank lines after Louise's line. Considering how
rare it would be that a writer wants to include multiple blank lines
in a screenplay, and can actually convince readers that it's not a
mistake, the decision to only export single blank lines is a
no-brainer.

To force a blank link, see https://github.com/rnkn/fountain-mode/issues/18

### Comments (Boneyard)

Fountain Mode supports two comments syntaxes.

    /* this text is a comment */

    // this text is
    // also a comment

Both syntax will be parsed as comments, however you can make the
latter default with the option `fountain-switch-comment-syntax`. The
reason for supporting both isn't rocket science, Fountain takes its
commenting syntax from the C programming language, which has a
[well-documented problem](https://en.wikipedia.org/wiki/C_syntax#Comments)
of accidental nested comments. This problem is already solved; I'm
just taking the same solution and applying it here.

### Transitions

The official spec says transitions end in `TO:` but in the spirit of
open source, you can add whatever suffixes you like to
`fountain-trans-list`.

### Punctuation

The official spec says that no conversion is performed on punctuation.
This doesn't work well for Emacs if you want to include "smart
quotes". Setting the option `fountain-export-convert-quotes` will
convert TeX-style quotes in the following:

    TITLE: ``DON'T LOOK NOW''
    
    TITLE: “DON’T LOOK NOW”

### Non-breaking Space

Non-breaking spaces are useful for avoiding hanging dashes and make sure
names and such remain on the same line. It's just cleaner.

You can insert a non-breaking space by inserting `\\s` (backslash
space). The following will prevent a hanging dash at the end of
Charlie's line.

    CHARLIE
    I don't want to deal with any hanging dashes, I'm\ -
    
    STEPHANIE
    Too dashing?

For compatibility with other Fountain apps, you can add a non-breaking
space with `C-x 8 RET non-breaking space RET`.
