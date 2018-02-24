
# Table of Contents

1.  [Defined in core](#orgf0ab5e2)
    1.  [Commands](#orgac99504)
        1.  [moon/switch-theme](#org8e25bf3)
        2.  [moon/load-font](#org0549a0f)
        3.  [moon/rename-file](#org8b4688c)
    2.  [Macros](#orgc705668)
        1.  [customize|](#org62dd3e3)
        2.  [moon-set-font|](#org7a38449)
        3.  [change-cursor-on-hook|](#org8f83833)
        4.  [add-hook-for-once|](#org1d33c75)
        5.  [delay-load|](#org5bdc8db)
        6.  [load|](#org6961a05)
        7.  [async-load|](#org7a8e881)
    3.  [Functions](#org75bdb80)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="orgf0ab5e2"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="orgac99504"></a>

## Commands


<a id="org8e25bf3"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org0549a0f"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="org8b4688c"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="orgc705668"></a>

## Macros


<a id="org62dd3e3"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="org7a38449"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="org8f83833"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="org1d33c75"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="org5bdc8db"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="org6961a05"></a>

### load|

Just load a file relative to current file's path.


<a id="org7a8e881"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE))


<a id="org75bdb80"></a>

## Functions

---

<div style="float:left;">

[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/customization)

</div>

<div class="align-right">

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/core)

</div>

