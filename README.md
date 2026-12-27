# Screen Time

How long each app had your attention, per day, on Hyprland: today, the last 7 and 30 days.

```
scripts/screentime   (and at login: scripts/dotfiles screentime daemon)
```

Needs: Quickshell, Python 3, Hyprland (the daemon follows its focused window), and the Material Symbols Rounded font for the icons. Its look is Material 3
Expressive; the colours are in `shared/screentime/settings/Colors.qml` (link it to a matugen output to follow
your wallpaper). Its sounds are at half volume: `{"sounds": 0}` in `~/.local/state/dotfiles-shared.json`
turns them off. The `.desktop` file in `shared/screentime/` points at the script by an absolute path: change it
to where you put this.

This repo is a copy of `shared/screentime` from [Boing-Git/Dotfiles](https://github.com/Boing-Git/Dotfiles), made
by its `dotfiles publish`: changes are made there, so open issues and pull requests there.
