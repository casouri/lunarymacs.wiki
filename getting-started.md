
# Table of Contents

1.  [Packages](#org48a7c92)
    1.  [About you private stars](#orga467be4)
    2.  [Inside a star](#orgb929a48)
        1.  [package.el](#org5d32b4d)
        2.  [config.el](#orgc4e18bb)
        3.  [autoload.el or autoload/xxx.el](#org62a2b78)
    3.  [After you made any change](#org190d0e2)
2.  [If anything broke](#orgc1ed6d2)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="org48a7c92"></a>

# Packages

Stars are bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in `.emacs.d/star` is grouping dirs. 
e.g. `star/completion`
Under them are the indivisual stars.


<a id="orga467be4"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="orgb929a48"></a>

## Inside a star


<a id="org5d32b4d"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
    	  evil-surround
    	  evil-matchit)


<a id="orgc4e18bb"></a>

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


<a id="org62a2b78"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="org190d0e2"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="orgc1ed6d2"></a>

# If anything broke

Report an issue. 

