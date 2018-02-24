
# Table of Contents

1.  [Defined in core](#org8936aa6)
    1.  [Commands](#org13501af)
        1.  [moon/switch-theme](#orgb370387)
        2.  [moon/load-font](#org13eb824)
        3.  [moon/rename-file](#org601d0e3)
    2.  [Macros](#orge89016a)
        1.  [customize|](#org3731f85)
        2.  [moon-set-font|](#org28d0af6)
        3.  [change-cursor-on-hook|](#org971243e)
        4.  [add-hook-for-once|](#orgf577f00)
        5.  [delay-load|](#orga94c637)
        6.  [load|](#org2e1339e)
        7.  [async-load|](#orgd1c6566)
    3.  [Functions](#org221e802)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="org8936aa6"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="org13501af"></a>

## Commands


<a id="orgb370387"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org13eb824"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="org601d0e3"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="orge89016a"></a>

## Macros


<a id="org3731f85"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="org28d0af6"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="org971243e"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="orgf577f00"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="orga94c637"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="org2e1339e"></a>

### load|

Just load a file relative to current file's path.


<a id="orgd1c6566"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE))


<a id="org221e802"></a>

## Functions

---

<div align=left>

[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/customization)

</div>

<div align=right>

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/core)

</div>

