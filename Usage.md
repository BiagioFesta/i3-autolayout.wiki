# Synopsis

```
i3-autolayout --help

USAGE:
    i3-autolayout <SUBCOMMAND>

...

SUBCOMMANDS:
    autolayout
    tabmode       
```

## AutoLayout
Generally, in order to start autolayout service just execute the following command:

```
i3-autolayout autolayout
```

This service is the command which automatically organizes the layout of your windows on the screen for a better fitting.

## TabMode

*(Available from the version 0.2.0)*

Personally, I sometimes find myself in the situation when I have a bunch of opened windows on a workspace. 
However, at one point I could need to focus on a single window at a time; moreover, the windows might be too small in the current layout. 

Therefore, I would need having all those windows in a tabbed layout, where each window is displayed in a single tab.

If you have a layout where windows have been split or organized in a not trivial way, the above setup might be a bit tricky to achieve. 

That is because how *i3wm* works, having windows and containers in a tree fashion structure.

`i3-autolayout` offers a simple command to obtain a tabbed layout with one single window per tab.

```
i3-autolayout tabmode
```

This command is "one-shot": it adjusts the layout in the currently active workspace, and it terminates.

Of course, you can bind this command in your i3 configuration (generally, `~/.config/i3/config`). For example:

```
bindsym $mod+w exec i3-autolayout tabmode
```

![DEMO Tab Mode](https://github.com/BiagioFesta/i3-autolayout/blob/main/img/i3-tabmode.gif)