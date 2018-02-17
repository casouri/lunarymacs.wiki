
# Table of Contents

1.  [Packages](#org36e884f)
    1.  [About you private stars](#org84ffaf7)
    2.  [Inside a star](#org1c5c5af)
        1.  [package.el](#org3f9abf2)
        2.  [config.el](#org64d65cc)
        3.  [autoload.el or autoload/xxx.el](#org848f7c7)
    3.  [After you made any change](#org8d6fa61)
2.  [If anything broke](#org0848277)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="org36e884f"></a>

# Packages

Directory star is bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in star is grouping dirs. 
Under them are the indivisual stars.


<a id="org84ffaf7"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org1c5c5af"></a>

## Inside a star


<a id="org3f9abf2"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
              evil-surround
              evil-matchit)


<a id="org64d65cc"></a>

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


<a id="org848f7c7"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="org8d6fa61"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org0848277"></a>

# If anything broke

Report an issue. 

