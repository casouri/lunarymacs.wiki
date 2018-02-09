
# Table of Contents

1.  [Packages](#org13c7846)
    1.  [About you private stars](#orgb369ad6)
    2.  [Inside a star](#org440b4bd)
        1.  [package.el](#org380e39d)
        2.  [config.el](#org921b79b)
        3.  [autoload.el or autoload/xxx.el](#org0199db0)
    3.  [After you made any change](#orgb10d911)
2.  [If anything broke](#org736a29f)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="org13c7846"></a>

# Packages

Directory star is bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in star is grouping dirs. 
Under them are the indivisual stars.


<a id="orgb369ad6"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org440b4bd"></a>

## Inside a star


<a id="org380e39d"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
              evil-surround
              evil-matchit)


<a id="org921b79b"></a>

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


<a id="org0199db0"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="orgb10d911"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org736a29f"></a>

# If anything broke

Report a issue, duh. 

