
# Table of Contents

1.  [Defined in core](#org40fb935)
    1.  [Commands](#orgad56c15)
        1.  [moon/switch-theme](#org2e81c71)
        2.  [moon/load-font](#org60b469b)
        3.  [moon/rename-file](#orgce3a12e)
    2.  [Macros](#orga58db1c)
        1.  [customize|](#org0026d2a)
        2.  [moon-set-font|](#orgb7797a2)
        3.  [change-cursor-on-hook|](#orgb81b43e)
        4.  [add-hook-for-once|](#orge269a5a)
        5.  [delay-load|](#org375fa75)
        6.  [load|](#org019bb97)
        7.  [async-load|](#org730143b)
    3.  [Functions](#orgb8a4e28)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="org40fb935"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="orgad56c15"></a>

## Commands


<a id="org2e81c71"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org60b469b"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="orgce3a12e"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="orga58db1c"></a>

## Macros


<a id="org0026d2a"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="orgb7797a2"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="orgb81b43e"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="orge269a5a"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="org375fa75"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="org019bb97"></a>

### load|

Just load a file relative to current file's path.


<a id="org730143b"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="orgb8a4e28"></a>

## Functions

