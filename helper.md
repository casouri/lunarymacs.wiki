
# Table of Contents

1.  [Defined in core](#orga448bc8)
    1.  [Commands](#orgb1deaed)
        1.  [moon/switch-theme](#org6ca6d5e)
        2.  [moon/load-font](#orgd71cb1a)
        3.  [moon/rename-file](#org64b7b1a)
    2.  [Macros](#org199856d)
        1.  [customize|](#orge310f5e)
        2.  [moon-set-font|](#orga74ee13)
        3.  [change-cursor-on-hook|](#orge993096)
        4.  [add-hook-for-once|](#org4936e2b)
        5.  [delay-load|](#org08e5564)
        6.  [load|](#org5e04bce)
        7.  [async-load|](#orgc568351)
    3.  [Functions](#orgefa94e4)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="orga448bc8"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="orgb1deaed"></a>

## Commands


<a id="org6ca6d5e"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="orgd71cb1a"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="org64b7b1a"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="org199856d"></a>

## Macros


<a id="orge310f5e"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="orga74ee13"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="orge993096"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="org4936e2b"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="org08e5564"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="org5e04bce"></a>

### load|

Just load a file relative to current file's path.


<a id="orgc568351"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="orgefa94e4"></a>

## Functions

  
[Previous page ( ﾟДﾟ)ﾉ](https://github.com/casouri/lunarymacs/wiki/customization)

[Next page (￣▽￣)ノ](https://github.com/casouri/lunarymacs/wiki/core)

