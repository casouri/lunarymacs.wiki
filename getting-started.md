
# Table of Contents

1.  [Packages](#orga741491)
    1.  [About you private stars](#orgbcd142b)
    2.  [Inside a star](#org45d13f5)
        1.  [package.el](#org8391c72)
        2.  [config.el](#orge7c4fb4)
        3.  [autoload.el or autoload/xxx.el](#orgd9c061d)
    3.  [After you made any change](#org6a0e6b4)
2.  [If anything broke](#org2b976df)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="orga741491"></a>

# Packages

Stars are bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in `.emacs.d/star` is grouping dirs. 
e.g. `star/completion`
Under them are the indivisual stars.


<a id="orgbcd142b"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org45d13f5"></a>

## Inside a star


<a id="org8391c72"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
    	  evil-surround
    	  evil-matchit)


<a id="orge7c4fb4"></a>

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


<a id="orgd9c061d"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="org6a0e6b4"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org2b976df"></a>

# If anything broke

Report an issue. 

