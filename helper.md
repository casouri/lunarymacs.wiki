
# Table of Contents

1.  [Defined in core](#orga0ff4c2)
    1.  [Commands](#org8e64df9)
        1.  [moon/switch-theme](#org1cf8946)
        2.  [moon/load-font](#orge4867ed)
        3.  [moon/rename-file](#orgc651910)
    2.  [Macros](#orgb080265)
        1.  [customize|](#orgf83a24d)
        2.  [moon-set-font|](#orgba98b06)
        3.  [change-cursor-on-hook|](#orgacf5c6a)
        4.  [add-hook-for-once|](#org861bee3)
        5.  [delay-load|](#orgc023d35)
        6.  [load|](#org9086f66)
        7.  [async-load|](#org2d6ec3a)
    3.  [Functions](#orga405cea)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="orga0ff4c2"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="org8e64df9"></a>

## Commands


<a id="org1cf8946"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="orge4867ed"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="orgc651910"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="orgb080265"></a>

## Macros


<a id="orgf83a24d"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="orgba98b06"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="orgacf5c6a"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="org861bee3"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="orgc023d35"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="org9086f66"></a>

### load|

Just load a file relative to current file's path.


<a id="org2d6ec3a"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="orga405cea"></a>

## Functions

---

[Previous page ( ﾟДﾟ)ﾉ](https://github.com/casouri/lunarymacs/wiki/customization)

[Next page (￣▽￣)ノ](https://github.com/casouri/lunarymacs/wiki/core)

