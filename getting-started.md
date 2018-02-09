
# Table of Contents

1.  [Packages](#org3d029f2)
    1.  [About you private stars](#orgec50e0a)
    2.  [Inside a star](#org6d35178)
        1.  [package.el](#org026dd86)
        2.  [config.el](#org0488983)
        3.  [autoload.el or autoload/xxx.el](#orgfe9cc98)
    3.  [After you made any change](#orga3bc5c0)
2.  [If anything broke](#org0583525)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="org3d029f2"></a>

# Packages

Directory star is bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in star is grouping dirs. 
Under them are the indivisual stars.


<a id="orgec50e0a"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org6d35178"></a>

## Inside a star


<a id="org026dd86"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
              evil-surround
              evil-matchit)


<a id="org0488983"></a>

### config.el

Here you define variables, and declare `use-package`, `post-config` and `pre-init`.

Example:

    (use-package| evil
     :config (evil-mode 1))
    
    (use-package evil-surround
    :hook (evil-visual-state . (lambda () (global-evil-surround-mode))))
    
    (post-config| some-package
     (evil-match-mode)
     (message "it works!"))
    
    (pre-init| some-package
     (message "some package initing"))


<a id="orgfe9cc98"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="orga3bc5c0"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org0583525"></a>

# If anything broke

Report a issue, duh. 

