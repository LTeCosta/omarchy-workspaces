# Workspaces

[Omarchy](https://omarchy.org)'s workspace indicators with two additions. It is a copy of Omarchy's built-in `omarchy.workspaces` widget and replaces it on the bar.

- **Hidden windows.** When a workspace holds a full-size window (maximized or fullscreen) that hides others, its button takes the theme's active window border color, and the layout glyph of the workspace in view carries an asterisk in whichever of the theme's background or foreground contrasts more with that color (black or white when neither reaches 4.5:1).
- **Secondary laptop panel.** A laptop panel (`eDP-*`) beside an active external monitor lists only its first workspace, for setups where the external monitor holds the workspaces and the laptop panel is a side display.

Everything else is Omarchy's widget as it was when copied.

## Install

```bash
omarchy plugin add https://github.com/LTeCosta/omarchy-workspaces.git
omarchy plugin enable io.github.ltecosta.workspaces
```

Put it where `omarchy.workspaces` was and take that one off the bar. The manifest declares itself a clone of `omarchy.workspaces`, which gives it the same access to Omarchy's services.

Update it with `omarchy plugin update io.github.ltecosta.workspaces`.

## Keeping up with Omarchy

Being a copy, it does not follow changes Omarchy makes to its own widget. After an Omarchy update, compare it with `$OMARCHY_PATH/shell/plugins/bar/widgets/Workspaces.qml` and carry the changes over.

## License

MIT. Based on Omarchy's workspaces widget, © David Heinemeier Hansson, MIT; both notices are in [LICENSE](LICENSE).
