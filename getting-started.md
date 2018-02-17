
# Table of Contents

1.  [Packages](#org75fca88)
    1.  [About you private stars](#org8813c96)
    2.  [Inside a star](#org23851da)
        1.  [package.el](#org7dfc4a1)
        2.  [config.el](#org9309943)
        3.  [autoload.el or autoload/xxx.el](#org35985bf)
    3.  [After you made any change](#orgd184651)
2.  [If anything broke](#org8f58816)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="org75fca88"></a>

# Packages

Stars are bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in `.emacs.d/star` is grouping dirs. 
e.g. `star/completion`
Under them are the indivisual stars.


<a id="org8813c96"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org23851da"></a>

## Inside a star


<a id="org7dfc4a1"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
    	  evil-surround
    	  evil-matchit)


<a id="org9309943"></a>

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


<a id="org35985bf"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="orgd184651"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org8f58816"></a>

# If anything broke

Report an issue. 

