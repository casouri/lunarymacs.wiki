
# Table of Contents

1.  [Packages](#org3443801)
    1.  [About you private stars](#orgdff88c1)
    2.  [Inside a star](#orge3bfb88)
        1.  [package.el](#org5b3c37e)
        2.  [config.el](#orgc917785)
        3.  [autoload.el or autoload/xxx.el](#orgacd03ac)
    3.  [After you made any change](#org1409538)
2.  [If anything broke](#org7d7214f)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="org3443801"></a>

# Packages

Stars are bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in `.emacs.d/star` is grouping dirs. 
e.g. `star/completion`
Under them are the indivisual stars.


<a id="orgdff88c1"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="orge3bfb88"></a>

## Inside a star


<a id="org5b3c37e"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
    	  evil-surround
    	  evil-matchit)


<a id="orgc917785"></a>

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
    
    (after| ivy
     (something))


<a id="orgacd03ac"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="org1409538"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org7d7214f"></a>

# If anything broke

Report an issue. 

