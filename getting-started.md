
# Table of Contents

1.  [Packages](#org3d30083)
    1.  [About you private stars](#orgc92d1c2)
    2.  [Inside a star](#org712701c)
        1.  [package.el](#org134310b)
        2.  [config.el](#org7846460)
        3.  [autoload.el or autoload/xxx.el](#orgcd8a5f5)
    3.  [After you made any change](#org0c50817)
2.  [If anything broke](#org28ede17)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="org3d30083"></a>

# Packages

Directory star is bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in star is grouping dirs. 
Under them are the indivisual stars.


<a id="orgc92d1c2"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org712701c"></a>

## Inside a star


<a id="org134310b"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
              evil-surround
              evil-matchit)


<a id="org7846460"></a>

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


<a id="orgcd8a5f5"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="org0c50817"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org28ede17"></a>

# If anything broke

Report a issue, duh. 

