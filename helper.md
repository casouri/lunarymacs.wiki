
# Table of Contents

1.  [Defined in core](#orgef770d2)
    1.  [Commands](#org9b1f2e1)
        1.  [moon/switch-theme](#org2cd2318)
        2.  [moon/load-font](#org13fb283)
        3.  [moon/rename-file](#orgac25a83)
    2.  [Macros](#orgbbfc418)
        1.  [customize|](#orgd5de722)
        2.  [moon-set-font|](#orgf15e00a)
        3.  [change-cursor-on-hook|](#org1bdb873)
        4.  [add-hook-for-once|](#orgbcc1677)
        5.  [delay-load|](#orgb20f29c)
        6.  [load|](#orgb775a22)
        7.  [async-load|](#org5349ee5)
    3.  [Functions](#orge7743f5)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="orgef770d2"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="org9b1f2e1"></a>

## Commands


<a id="org2cd2318"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org13fb283"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="orgac25a83"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="orgbbfc418"></a>

## Macros


<a id="orgd5de722"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="orgf15e00a"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="org1bdb873"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="orgbcc1677"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="orgb20f29c"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="orgb775a22"></a>

### load|

Just load a file relative to current file's path.


<a id="org5349ee5"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE))


<a id="orge7743f5"></a>

## Functions

---

<div align=left>

[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/customization)

</div>

<div align=right>

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/core)

</div>

\#+ATTR<sub>HTML</sub> :style float:left;
[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/customization)

\#+ATTR<sub>HTML</sub> :style float:right;
[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/core)

