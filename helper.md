
# Table of Contents

1.  [Defined in core](#orga6f2c82)
    1.  [Commands](#orgd2b1abc)
        1.  [moon/switch-theme](#org2a9999b)
        2.  [moon/load-font](#org8d6d0cb)
        3.  [moon/rename-file](#org9e8ffa1)
    2.  [Macros](#org0004cf4)
        1.  [customize|](#org6f84a2c)
        2.  [moon-set-font|](#orgbd0ca37)
        3.  [change-cursor-on-hook|](#org2ecabdb)
        4.  [add-hook-for-once|](#orgc6b6f3e)
        5.  [delay-load|](#orgcc58a72)
        6.  [load|](#org899d088)
        7.  [async-load|](#org264ca6a)
    3.  [Functions](#org80b0c87)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="orga6f2c82"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="orgd2b1abc"></a>

## Commands


<a id="org2a9999b"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org8d6d0cb"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="org9e8ffa1"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="org0004cf4"></a>

## Macros


<a id="org6f84a2c"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="orgbd0ca37"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="org2ecabdb"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="orgc6b6f3e"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="orgcc58a72"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="org899d088"></a>

### load|

Just load a file relative to current file's path.


<a id="org264ca6a"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="org80b0c87"></a>

## Functions

---

<div>

<p style="float:left;">

[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/customization)

</p>

<p style="float:right;">

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/core)

</p>

</div>

