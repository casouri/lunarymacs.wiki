
# Table of Contents

1.  [Defined in core](#org9104b03)
    1.  [Commands](#org24bd4f6)
        1.  [moon/switch-theme](#orgfefe111)
        2.  [moon/load-font](#org6364ebb)
        3.  [moon/rename-file](#org5118635)
    2.  [Macros](#org1d8734d)
        1.  [customize|](#org2620d2b)
        2.  [moon-set-font|](#orgdf95f86)
        3.  [change-cursor-on-hook|](#orgef14f1f)
        4.  [add-hook-for-once|](#org810580c)
        5.  [delay-load|](#org74f55f2)
        6.  [load|](#org16cfbc1)
        7.  [async-load|](#org24b6ca0)
    3.  [Functions](#org3c54e65)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="org9104b03"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="org24bd4f6"></a>

## Commands


<a id="orgfefe111"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org6364ebb"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="org5118635"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="org1d8734d"></a>

## Macros


<a id="org2620d2b"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="orgdf95f86"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="orgef14f1f"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="org810580c"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="org74f55f2"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="org16cfbc1"></a>

### load|

Just load a file relative to current file's path.


<a id="org24b6ca0"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="org3c54e65"></a>

## Functions

---

[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/customization)

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/core)

