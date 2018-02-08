<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. Packages</a>
<ul>
<li><a href="#sec-1-1">1.1. About you private stars</a></li>
<li><a href="#sec-1-2">1.2. Inside a star</a>
<ul>
<li><a href="#sec-1-2-1">1.2.1. package.el</a></li>
<li><a href="#sec-1-2-2">1.2.2. config.el</a></li>
<li><a href="#sec-1-2-3">1.2.3. autoload.el or autoload/xxx.el</a></li>
</ul>
</li>
<li><a href="#sec-1-3">1.3. After you made any change</a></li>
</ul>
</li>
<li><a href="#sec-2">2. If anything broke</a></li>
</ul>
</div>
</div>

The overall structure is very similar to doom-emacs, 
since I basically modeled after hlisnner.

# Packages<a id="sec-1" name="sec-1"></a>

Directory star is bassically modules in doom-emacs and layers in spacemacs.
It contains your configurations.
Each sub-dir in star is grouping dirs. 
Under them are the indivisual stars.

## About you private stars<a id="sec-1-1" name="sec-1-1"></a>

You can just put them under star dir.
Git ignores any star that are not marked "!" in `.gitignore`

## Inside a star<a id="sec-1-2" name="sec-1-2"></a>

### package.el<a id="sec-1-2-1" name="sec-1-2-1"></a>

Similar to doom-emacs, you just use `package|` macro to declare packages
so they will be installed.

Example:

    (package| evil
              evil-surround
              evil-matchit)

### config.el<a id="sec-1-2-2" name="sec-1-2-2"></a>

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

### autoload.el or autoload/xxx.el<a id="sec-1-2-3" name="sec-1-2-3"></a>

Here you define you autoload functions.

## After you made any change<a id="sec-1-3" name="sec-1-3"></a>

    # to install package and reload autoload
    make 
    
    # all avaliable functions
    make install
    make update
    make autoremove
    make autoload

# If anything broke<a id="sec-2" name="sec-2"></a>

Report a issue, duh.
