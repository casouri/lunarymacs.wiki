
# Table of Contents

1.  [Defined in core](#orgf03e3ae)
    1.  [Commands](#org2960ed0)
        1.  [moon/switch-theme](#org07b5559)
        2.  [moon/load-font](#orgc01beca)
        3.  [moon/rename-file](#orga30bc74)
    2.  [Macros](#org33360e0)
        1.  [customize|](#org9a91154)
        2.  [moon-set-font|](#org97904a5)
        3.  [change-cursor-on-hook|](#orgb6dfd5c)
        4.  [add-hook-for-once|](#orgcaa7051)
        5.  [delay-load|](#org07493a3)
        6.  [load|](#org3e850d9)
        7.  [async-load|](#org1c87988)
    3.  [Functions](#orgbdde83d)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="orgf03e3ae"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="org2960ed0"></a>

## Commands


<a id="org07b5559"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="orgc01beca"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="orga30bc74"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="org33360e0"></a>

## Macros


<a id="org9a91154"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="org97904a5"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="orgb6dfd5c"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="orgcaa7051"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="org07493a3"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="org3e850d9"></a>

### load|

Just load a file relative to current file's path.


<a id="org1c87988"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="orgbdde83d"></a>

## Functions

---

<div align=left>

[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/customization)

</div>

<div align=right>

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/core)

</div>

