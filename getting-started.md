
# Table of Contents

1.  [Packages](#orgb5a4bb6)
    1.  [About you private stars](#org91a3253)
    2.  [Inside a star](#orgc39e0ab)
        1.  [package.el](#org6307189)
        2.  [config.el](#org31faafa)
        3.  [autoload.el or autoload/xxx.el](#orgcba7890)
    3.  [After you made any change](#orgd2dcecd)
2.  [If anything broke](#orgb294588)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="orgb5a4bb6"></a>

# Packages

Directory star is bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in star is grouping dirs. 
Under them are the indivisual stars.


<a id="org91a3253"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="orgc39e0ab"></a>

## Inside a star


<a id="org6307189"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
              evil-surround
              evil-matchit)


<a id="org31faafa"></a>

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


<a id="orgcba7890"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="orgd2dcecd"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="orgb294588"></a>

# If anything broke

Report an issue. 

