
# Table of Contents

1.  [Packages](#orgd9a90e5)
    1.  [About you private stars](#orga35f581)
    2.  [Inside a star](#org3d6333a)
        1.  [package.el](#org31f0a19)
        2.  [config.el](#orge15f562)
        3.  [autoload.el or autoload/xxx.el](#orgf8269fe)
    3.  [After you made any change](#org5cbd5a2)
2.  [If anything broke](#orgd0a692a)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="orgd9a90e5"></a>

# Packages

Directory star is bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in star is grouping dirs. 
Under them are the indivisual stars.


<a id="orga35f581"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org3d6333a"></a>

## Inside a star


<a id="org31f0a19"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
              evil-surround
              evil-matchit)


<a id="orge15f562"></a>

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


<a id="orgf8269fe"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="org5cbd5a2"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="orgd0a692a"></a>

# If anything broke

Report a issue, duh. 

