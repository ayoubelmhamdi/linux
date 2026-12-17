# DISPLAY MANAGER

i like to config `/var/service/agetty-tty1/conf` to auto select the $USER and prompt me for a password, then it select the login shell from `/etc/passwd` or when user  `chsh` to select default zsh.

the login shell soured once on login, so it's help me exec `startx`.
but the new technologies is stupid.

we need to communicate using  dbus so we need to initialise this env value `$DBUS_SESSION_BUS_ADDRESS`, i tried many solution, but for example `anydesk` doesn't work.
Solution is to use `lightdm`:

`lightdm` need the `dwm.desktop` to start and add it to list of which `display managers`.
`/etc/lightdm/lightdm.conf`

```
[Seat:*]
user-session=dwm
session-wrapper=/etc/lightdm/Xsession
greeter-session=lightdm-gtk-greeter
# autologin without password
# autologin-user=mhamdi
# autologin-user-timeout=0
autologin-session=dwm
```

and the in `/usr/share/xsessions/dwm.desktop` we can run the `.xinitrc` as usually doing.
```
[Desktop Entry]
Name=dwm
Comment=dynamic window manager
Exec=zsh -l -c /home/mhamdi/.xinitrc
Type=Application
DesktopNames=dwm
```

- `zsh -l` : login shell if can help me to source `~/.zsh_profile`
- if this file `/home/mhamdi/.xinitrc` have shebang, we may use it without `zsh -l` and if not care about previous axe.


# SETUP NEW LINUX

npm config set prefix "$HOME/.local"
```bash
mkdir -p ~/.local/bin
mkdir -p ~/.local/lib
npm config set prefix "$HOME/.local"
```
