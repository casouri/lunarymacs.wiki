
# Table of Contents

1.  [Defined in core](#org1895859)
    1.  [Commands](#orga8caff1)
        1.  [moon/switch-theme](#org7790643)
        2.  [moon/load-font](#org034b8a9)
        3.  [moon/rename-file](#org615ca6c)
    2.  [Macros](#orgbc74dfa)
        1.  [customize|](#orgf0ec8a5)
        2.  [moon-set-font|](#org0d4fceb)
        3.  [change-cursor-on-hook|](#org84d9fec)
        4.  [add-hook-for-once|](#org5ce41bf)
        5.  [delay-load|](#orgb12b236)
        6.  [load|](#orgb368eb9)
        7.  [async-load|](#org8d8ecd5)
    3.  [Functions](#orgbd9fe99)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="org1895859"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="orga8caff1"></a>

## Commands


<a id="org7790643"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org034b8a9"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="org615ca6c"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="orgbc74dfa"></a>

## Macros


<a id="orgf0ec8a5"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="org0d4fceb"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="org84d9fec"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="org5ce41bf"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="orgb12b236"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="orgb368eb9"></a>

### load|

Just load a file relative to current file's path.


<a id="org8d8ecd5"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE))


<a id="orgbd9fe99"></a>

## Functions

---

<div align=left>

[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/customization)

</div>

<div align=right>

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/core)

</div>

