
# Table of Contents

1.  [Packages](#org87072b4)
    1.  [About you private stars](#org47921b1)
    2.  [Inside a star](#orgaa0af3f)
        1.  [package.el](#org5876daa)
        2.  [config.el](#orgb48aef5)
        3.  [autoload.el or autoload/xxx.el](#orgecb5c2f)
    3.  [After you made any change](#orgf81dd19)
2.  [If anything broke](#org993679b)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="org87072b4"></a>

# Packages

Stars are bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in `.emacs.d/star` is grouping dirs. 
e.g. `star/completion`
Under them are the indivisual stars.


<a id="org47921b1"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="orgaa0af3f"></a>

## Inside a star


<a id="org5876daa"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
    	  evil-surround
    	  evil-matchit)


<a id="orgb48aef5"></a>

### config.el

Here you define variables, and declare
`use-package`, `post-config`, `after` and `pre-init`.

-   **`use-package|`:** use it as if you are using `use-package`
-   **`pre-init|`:** expressions will be injected into corresponding packages

`use-package :init` flag.

-   **`after-load|`:** a thin wrapper around `with-eval-after-load`, expressions will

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
    
    (after-load| ivy
     (something))


<a id="orgecb5c2f"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="orgf81dd19"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org993679b"></a>

# If anything broke

Report an issue. 

[Next page (￣▽￣)ノ](https://github.com/casouri/lunarymacs/wiki/customization)

