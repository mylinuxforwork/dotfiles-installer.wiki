# Installation & Update

The ML4W Hyprland Settings App requires Flatpak:

```
# Install Flatpak on your distribution
# https://flatpak.org/setup/

```

Copy the following command into your terminal to install or update the app:

```
bash -c "$(curl -s https://raw.githubusercontent.com/mylinuxforwork/dotfiles-installer/master/setup.sh)"

```

After the installation you can start the app from your application launcher or with:

```
flatpak run com.ml4w.dotfilesinstaller
```

# Preferences

Click on the menu icon and select Preferences to configure the Dotfiles Installer.

![image](https://github.com/user-attachments/assets/7965a1e3-f0ba-4ab1-8c80-19699e36e5c8)

Define the target folder within your home folder for dotfiles to be installed. Default is .mydotfiles

Enter the launch command of your preferred terminal e.g.

* kitty for Kitty
* alacritty for Alacritty
* kgx for Gnome Terminal

The Dotfiles Installer installs dotfiles by creating symbolic links from the dotfiles folder to the target directories. You can disable the generation of symbolic links e.g., if you just want to text the Dotfiles Installer configuration, etc.