
# Table of Contents

1.  [Packages](#orge62b7fc)
    1.  [About you private stars](#org7139bc1)
    2.  [Inside a star](#org82b2612)
        1.  [package.el](#orgaa3f013)
        2.  [config.el](#orgd0191c1)
        3.  [autoload.el or autoload/xxx.el](#org00578b1)
    3.  [After you made any change](#orgb31ee64)
2.  [If anything broke](#org04541af)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="orge62b7fc"></a>

# Packages

Stars are bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in `.emacs.d/star` is grouping dirs. 
e.g. `star/completion`
Under them are the indivisual stars.


<a id="org7139bc1"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org82b2612"></a>

## Inside a star


<a id="orgaa3f013"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
    	  evil-surround
    	  evil-matchit)


<a id="orgd0191c1"></a>

### config.el

Here you define variables, and declare
`use-package`, `post-config`, `after` and `pre-init`.

-   **`use-package|`:** use it as if you are using `use-package`
-   **`pre-init|`:** expressions will be injected into corresponding packages

`use-package :init` flag.

-   **`after|`:** a thin wrapper around `with-eval-after-load`, expressions will

run right after the library is loaded, that's before `:config`

-   **`post-config|`:** expressions will be injected into corresponding packages

`use-package :config` flag.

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


<a id="org00578b1"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="orgb31ee64"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org04541af"></a>

# If anything broke

Report an issue. 

