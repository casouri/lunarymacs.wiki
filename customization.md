
# Table of Contents

1.  [Other customizations](#org9807884)

Most of the settings should be in `config.el` in stars.

However, for some settings that you want to change by your mood,
such as theme and font, you can expose an api and set them in `init.el`.

-   Before loading `package.el` and `config.el`.
    
    Set them in init.el.
-   After loading `package.e` and `config.el` and all package loaded
    
    Use `customize` macro.

For example in `init.el`:

    (customize| 
     (setq moon-maximize-on-startup t)
     (setq moon-normal-state-cursor-color (lambda () lunary-white))
     (setq moon-insert-state-cursor-color (lambda () spacemacs-yellow))
    )

It sets cursor color of normal state to white, 
that of insert state to yellow. 
There is also `doom-blue` and a bunch of colors that you can use.

These colors are all in `moon-color-book`. Check them out.


<a id="org9807884"></a>

# Other customizations

There are some helpers for changing ans setting theme and font.

Check them out in the [next page](https://github.com/casouri/lunarymacs/wiki/helper).

---

<div align=left>

[<<< Previous page ( ﾟДﾟ)ﾉ <<<](https://github.com/casouri/lunarymacs/wiki/getting-started)

</div>

<div align=right>

[>>> Next page (￣▽￣)ノ >>>](https://github.com/casouri/lunarymacs/wiki/helper)

</div>

