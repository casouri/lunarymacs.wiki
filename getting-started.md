
# Table of Contents

1.  [Packages](#orgb4ea987)
    1.  [About you private stars](#org9b80b8e)
    2.  [Inside a star](#orgbced6ec)
        1.  [package.el](#orgbbe6780)
        2.  [config.el](#org07cdf5d)
        3.  [autoload.el or autoload/xxx.el](#org1845caa)
    3.  [After you made any change](#org7bf0e6c)
2.  [If anything broke](#org82fffa8)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="orgb4ea987"></a>

# Packages

Directory star is bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in star is grouping dirs. 
Under them are the indivisual stars.


<a id="org9b80b8e"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="orgbced6ec"></a>

## Inside a star


<a id="orgbbe6780"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
              evil-surround
              evil-matchit)


<a id="org07cdf5d"></a>

### config.el

Here you define variables, and declare `use-package`, `post-config`, `after` and `pre-init`.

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
    
    (after| ivy
     (something))


<a id="org1845caa"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="org7bf0e6c"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org82fffa8"></a>

# If anything broke

Report an issue. 

