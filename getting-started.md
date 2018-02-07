
# Table of Contents

1.  [Packages](#org3db9f5f)
    1.  [About you private stars](#orgd9fc1f5)
    2.  [Inside a star](#org6bf77ba)
        1.  [package.el](#orgc804a14)
        2.  [config.el](#orgb5ed12b)
        3.  [autoload.el or autoload/xxx.el](#orgb9fac72)
    3.  [After you made any change](#org7264b00)
2.  [If anything broke](#org5e439c1)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="org3db9f5f"></a>

# Packages

Directory star is bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in star is grouping dirs. 
Under them are the indivisual stars.


<a id="orgd9fc1f5"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org6bf77ba"></a>

## Inside a star


<a id="orgc804a14"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
              evil-surround
              evil-matchit)


<a id="orgb5ed12b"></a>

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


<a id="orgb9fac72"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="org7264b00"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org5e439c1"></a>

# If anything broke

Report a issue, duh. 

