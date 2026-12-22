# Changelog

## 1.1.1

- Each bar finds its monitor's block of workspaces in the file Omarchy 4.6 keeps them in, so it lists its own monitor's workspaces even while that monitor shows another one's.
- Switching workspaces goes straight to Hyprland instead of starting a shell for `hyprctl`.
- The buttons are only built again when the workspaces listed change.

## 1.1.0

- A workspace whose full-size window hides others is marked with an asterisk inside its colored layout glyph, in a color chosen to contrast with it, instead of the count of hidden windows. The mark fits inside each layout glyph, the floating triangle included.

## 1.0.0

- Based on Omarchy's `omarchy.workspaces` widget.
- A workspace button whose workspace holds a full-size (maximized or fullscreen) window takes the theme's active border color, and its glyph shows how many windows that window hides.
- A laptop panel that is the secondary display, beside an active external monitor, shows only its first workspace.
