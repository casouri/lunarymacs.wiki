
# Table of Contents

1.  [Defined in core](#org163b6cc)
    1.  [Commands](#orgd9a0e6b)
        1.  [moon/switch-theme](#orgf422487)
        2.  [moon/load-font](#org0ce68cb)
        3.  [moon/rename-file](#org0f50bf2)
    2.  [Macros](#org701238d)
        1.  [customize|](#orge31e436)
        2.  [moon-set-font|](#org6df7b6a)
        3.  [change-cursor-on-hook|](#orgcff6b0f)
        4.  [add-hook-for-once|](#orgd32c05f)
        5.  [delay-load|](#orgbbc2c95)
        6.  [load|](#orgb339d1a)
        7.  [async-load|](#org7208a1c)
    3.  [Functions](#orgb2bf02c)

You have seen `moon|`, `use-package|`, 
`package|`, `pre-init|`,
`after-load|` and `post-config|` macro.

Besides them, there are some other helpers that can aid you
when configuring Emacs.

Use C-h f to find documentation about them.


<a id="org163b6cc"></a>

# Defined in core

These helpers are defined in core so they are always avaliable.
Other helpers may be in a star so you have to enable that star
to use them.


<a id="orgd9a0e6b"></a>

## Commands


<a id="orgf422487"></a>

### moon/switch-theme

switch theme to the next one in `moon-toggle-theme-list`.
Default value of `moon-toggle-theme-list` is 
'(spacemacs-dark spacemacs-light)


<a id="org0ce68cb"></a>

### moon/load-font

Prompt to let you select a font and load it.

Fonts are specified in `moon-magic-font-book`.
Each element is an alist with the form:
(name . (moon-set-font| configuration))
(name . (moon-set-font| :family "family" :weight ’weight))


<a id="org0f50bf2"></a>

### moon/rename-file

**I got this code from Stak Overflow:**
<https://stackoverflow.com/questions/384284/how-do-i-rename-an-open-file-in-emacs>

rename the current file


<a id="org701238d"></a>

## Macros


<a id="orge31e436"></a>

### customize|

It is explained in [customization](https://github.com/casouri/lunarymacs/wiki/customization) tab.


<a id="org6df7b6a"></a>

### moon-set-font|

Set font. Accepts \`font-spec' arguments.

e.g. :family :weight :size etc.


<a id="orgcff6b0f"></a>

### change-cursor-on-hook|

Change cursor color to COLOR when HOOK is activated.

COLOR is a function that returns a string that specify a color.
This way to change change cursor color depend on current theme
or something else


<a id="orgd32c05f"></a>

### add-hook-for-once|

Add FUNC to HOOK. And remove FUNC from HOOK at first call of FUNC.
Could be uedful for lazy loading.


<a id="orgbbc2c95"></a>

### delay-load|

Add FUNC to \`after-change-major-mode-hook' 
and remove FUNC from the hook at first call.


<a id="orgb339d1a"></a>

### load|

Just load a file relative to current file's path.


<a id="org7208a1c"></a>

### async-load|

Make a new thread to require the package

Expand to a expression like:

    (make-thread (lambda () (require 'PACKAGE)) NAME)

Use example:

    (use-package| PACKAGE :init (async-load| PACKAGE)


<a id="orgb2bf02c"></a>

## Functions

