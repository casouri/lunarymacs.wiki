
# Table of Contents

1.  [Defined in core](#org3630c3a)
    1.  [Commands](#orgb403bea)
        1.  [moon/switch-theme](#org82c9644)
        2.  [moon/load-font](#org8d07901)
        3.  [moon/rename-file](#orgeee8af3)
    2.  [Macros](#orgeeb3604)
        1.  [customize|](#orgda35004)
        2.  [moon-set-font|](#org4538c83)
        3.  [change-cursor-on-hook|](#orgc9e48c1)
        4.  [add-hook-for-once|](#orgdfe724a)
        5.  [delay-load|](#org6bc5742)
        6.  [load|](#orgf946ca3)
        7.  [async-load|](#org278f003)
    3.  [Functions](#orgb26e714)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="org3630c3a"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="orgb403bea"></a>

## Commands


<a id="org82c9644"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org8d07901"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="orgeee8af3"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="orgeeb3604"></a>

## Macros


<a id="orgda35004"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="org4538c83"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="orgc9e48c1"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="orgdfe724a"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="org6bc5742"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="orgf946ca3"></a>

### load|

Just load a file relative to current file's path.


<a id="org278f003"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="orgb26e714"></a>

## Functions

---

<div style="float:left;">

[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/customization)

</div>

<div style="float:right;">

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/core)

</div>

