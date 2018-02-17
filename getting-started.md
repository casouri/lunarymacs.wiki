
# Table of Contents

1.  [Packages](#org9102464)
    1.  [About you private stars](#org12b2422)
    2.  [Inside a star](#org43f0978)
        1.  [package.el](#org0c9500a)
        2.  [config.el](#org17d47d4)
        3.  [autoload.el or autoload/xxx.el](#org3c80551)
    3.  [After you made any change](#org4e2c23d)
2.  [If anything broke](#org4886f17)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="org9102464"></a>

# Packages

Directory star is bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in star is grouping dirs. 
Under them are the indivisual stars.


<a id="org12b2422"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org43f0978"></a>

## Inside a star


<a id="org0c9500a"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
              evil-surround
              evil-matchit)


<a id="org17d47d4"></a>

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


<a id="org3c80551"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="org4e2c23d"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org4886f17"></a>

# If anything broke

Report an issue. 

