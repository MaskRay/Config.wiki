```
gsettings set org.gnome.desktop.default-applications.terminal exec wezterm
```

Kanata
```
echo "SUBSYSTEM==\"misc\", KERNEL==\"uinput\", GROUP=\"uinput\", MODE=\"0660\"" | sudo tee /etc/udev/rules.d/uinput.rules
```
