<h1>Configuration</h1>
To configure neap, simply open your `~/.neaprc` with a text editor or use the command line switches (see neap --help for details).

The following is a sample `.neaprc` config file:

```
;neap v0.6.2 config file generated 2010-11-01 12:31:52
[neap]

;number of pixels between outer border and the actual grid
padding = 2

;number of pixels between grid boxes
spacing = 1

;foreground color (inactive desktops)
color_inactive = #333333

;highlight color (the active desktop)
color_active = #999999

;background color ("transparent" for transparent background)
color_background = transparent

;number of rows in desktop grid
rows = 0

;number of columns in desktop grid
columns = 0

;manual pager selection: virtual|viewport|auto
;pager = auto
```

Almost all options are self-explanatory, except maybe `rows`, `columns` and `pager`. If `rows` and `columns` are set to `0`, neap uses several mechanisms to determine the correct workspace layout. If you set the layout manually, neap will show at most `rows` x `columns` workspaces.

The pager option determines whether your window manager uses virtual desktops (like e.g. Openbox) or viewports (like Compiz). Setting pager to `auto` lets neap choose automatically.