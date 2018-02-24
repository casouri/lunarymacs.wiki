
# Table of Contents

1.  [Defined in core](#org1c10805)
    1.  [Commands](#org5908fa1)
        1.  [moon/switch-theme](#orge3394a6)
        2.  [moon/load-font](#org654a2f0)
        3.  [moon/rename-file](#org627e6af)
    2.  [Macros](#org35bce4f)
        1.  [customize|](#org79f251a)
        2.  [moon-set-font|](#org77f75dc)
        3.  [change-cursor-on-hook|](#org6c39e1e)
        4.  [add-hook-for-once|](#orgfe77d7a)
        5.  [delay-load|](#orga03ea7a)
        6.  [load|](#orgf335f05)
        7.  [async-load|](#org3115f4b)
    3.  [Functions](#orgbecfcc6)

You have seen `moon`, `use-package`, 
`package|`, `pre-init`,
`after-load` and `post-config` macro.

However, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="org1c10805"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="org5908fa1"></a>

## Commands


<a id="orge3394a6"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org654a2f0"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="org627e6af"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="org35bce4f"></a>

## Macros


<a id="org79f251a"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="org77f75dc"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="org6c39e1e"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="orgfe77d7a"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="orga03ea7a"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="orgf335f05"></a>

### load|

Just load a file relative to current file's path.


<a id="org3115f4b"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="orgbecfcc6"></a>

## Functions

