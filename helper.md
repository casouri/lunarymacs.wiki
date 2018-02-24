
# Table of Contents

1.  [Defined in core](#orgc809a15)
    1.  [Commands](#org1c9d55e)
        1.  [moon/switch-theme](#org3d86d3f)
        2.  [moon/load-font](#org42232ec)
        3.  [moon/rename-file](#org7e6d56a)
    2.  [Macros](#orgd57f04b)
        1.  [customize|](#orgb58335e)
        2.  [moon-set-font|](#orgbaf2092)
        3.  [change-cursor-on-hook|](#orgb4066c2)
        4.  [add-hook-for-once|](#org7864e8b)
        5.  [delay-load|](#org7398b96)
        6.  [load|](#orgad37bbc)
        7.  [async-load|](#orgc7ed04f)
    3.  [Functions](#org36ca65c)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="orgc809a15"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="org1c9d55e"></a>

## Commands


<a id="org3d86d3f"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org42232ec"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="org7e6d56a"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="orgd57f04b"></a>

## Macros


<a id="orgb58335e"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="orgbaf2092"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="orgb4066c2"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="org7864e8b"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="org7398b96"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="orgad37bbc"></a>

### load|

Just load a file relative to current file's path.


<a id="orgc7ed04f"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="org36ca65c"></a>

## Functions

---

<div>

<div style="float:left;">

[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/customization)

</div>

<div style="float:right;">

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/core)

</div>

</div>

