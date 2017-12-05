The Fountain syntax specification maintained by Stu Maschwitz and John
August is available at <http://fountain.io/syntax/>. The following
details additions to that specification specific to Fountain Mode.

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

### Transitions

The official spec says transitions end in `TO:` but in the spirit of
open source, you can add whatever suffixes you like to
`fountain-trans-list`.