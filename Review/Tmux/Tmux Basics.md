# Tmux Basics

## Attaching/Detaching From a Session

### Attach

```bash
tmux a <-t optional session name>
```

### Detach

```
Meta Key (Ctrl + b) + d
```

## Naming Sessions

```
tmux new -s <name>
```

## List Sessions

```
tmux ls
```

## Kill Session

```
tmux kill-session <-t optional session name>
```

## Kill All Sessions

```
tmux kill-server
```