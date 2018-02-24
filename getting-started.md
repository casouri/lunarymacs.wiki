
# Table of Contents

1.  [Packages](#orgfa1b27f)
    1.  [About you private stars](#org41dce6c)
    2.  [Inside a star](#org73b4010)
        1.  [package.el](#org8e9ee8d)
        2.  [config.el](#org4cbe881)
        3.  [autoload.el or autoload/xxx.el](#org65da088)
    3.  [After you made any change](#orgd8b4b30)
2.  [If anything broke](#org4ed4859)

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.


<a id="orgfa1b27f"></a>

# Packages

Stars are bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in `.emacs.d/star` is grouping dirs. 
e.g. `star/completion`
Under them are the indivisual stars.


<a id="org41dce6c"></a>

## About you private stars

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`


<a id="org73b4010"></a>

## Inside a star


<a id="org8e9ee8d"></a>

### package.el

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
    	  evil-surround
    	  evil-matchit)


<a id="org4cbe881"></a>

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


<a id="org65da088"></a>

### autoload.el or autoload/xxx.el

Here you define you autoload functions.


<a id="orgd8b4b30"></a>

## After you made any change

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload


<a id="org4ed4859"></a>

# If anything broke

Report an issue. 

---

<div align=right>

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/customization)

</div>

