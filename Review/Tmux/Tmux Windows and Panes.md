# Tmux Windows and Panes

## Panes

### Splitting/Making Panes

Split Vertically

```
Shift + 5 (%)
```

Split Horizontally

```
Shift + ' (")
```

### Moving Around Panes

Arrow Keys will allow movement from pane to pane.

```
q + <pane number>
```

This will move to a set pane given on a number.

### Resizing Panes

Grow panes in a given direction.

```
Ctrl + <Arrow Keys>
```

Predefined Layouts

```
Alt + <number>
```

- `1`: Make all panes same size vertically.
- `2`: Make all panes same size horizontally.
- `3`: Give primary space to first pane then split all other panes on bottom of screen
- `4`: Give primary space to first pane then split all other panes on right side of screen
- `5`: Split all panes into equal space across the screen

### Killing a Pane

Kills the current pane.

```
x
```

### Move Pane from One Window to Another

Move pane 1 from Window 2 to pane after 0 of Window 1

```
: join-pane -s 2.1 -t 1.0
```

## Windows

### Creating a New Window

```
c
```

### Moving to the Next Window

```
n
```

### Renaming a Window

Will let us type a name for our window.

```
,
```

### Move to a Given Window/Pane

```
w
```

Gives a list of all windows and sessions.

In this view if you hover over a given Window and hit `x` it will allow you to kill the window.

### Kill a Window

```
Shift + 7 (&)
```

### Join Windows as Panes

Merge Window 2 into Window 1 as panes 

```
: join-pane -s 2 -t 1
```