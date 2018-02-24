
# Table of Contents

1.  [Defined in core](#org3987fea)
    1.  [Commands](#org46122ea)
        1.  [moon/switch-theme](#org088b382)
        2.  [moon/load-font](#orgfdd68e0)
        3.  [moon/rename-file](#org4341595)
    2.  [Macros](#orga552716)
        1.  [customize|](#org13ef9fd)
        2.  [moon-set-font|](#org1d30dcb)
        3.  [change-cursor-on-hook|](#orgcab02a2)
        4.  [add-hook-for-once|](#org13dc6af)
        5.  [delay-load|](#org840bff0)
        6.  [load|](#org8655717)
        7.  [async-load|](#orgd1d1ab5)
    3.  [Functions](#orgcfb06a4)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="org3987fea"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="org46122ea"></a>

## Commands


<a id="org088b382"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="orgfdd68e0"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="org4341595"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="orga552716"></a>

## Macros


<a id="org13ef9fd"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="org1d30dcb"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="orgcab02a2"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="org13dc6af"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="org840bff0"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="org8655717"></a>

### load|

Just load a file relative to current file's path.


<a id="orgd1d1ab5"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="orgcfb06a4"></a>

## Functions

[Previous page ( ﾟДﾟ)ﾉ](https://github.com/casouri/lunarymacs/wiki/customization)
[Next page (￣▽￣)ノ](https://github.com/casouri/lunarymacs/wiki/core)

