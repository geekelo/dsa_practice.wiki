Installing Oh My Zsh on a Linux system is straightforward. Follow these steps:

1. **Install Zsh:**

   First, ensure that Zsh is installed on your system. You can install it using your package manager.

   For Debian-based distributions (like Ubuntu):
   ```bash
   sudo apt-get install zsh
   ```

   For Red Hat-based distributions (like Fedora):
   ```bash
   sudo dnf install zsh
   ```

2. **Set Zsh as the Default Shell:**

   You can change your default shell to Zsh using the `chsh` command:

   ```bash
   chsh -s $(which zsh)
   ```

   You will need to log out and log back in for the change to take effect.

3. **Install Oh My Zsh:**

   The easiest way to install Oh My Zsh is by using the provided installation script. You can run this directly from your terminal.

   ```bash
   sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
   ```

   If you prefer to use `wget` instead of `curl`, you can use:

   ```bash
   sh -c "$(wget https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh -O -)"
   ```

4. **Configure Oh My Zsh:**

   After the installation is complete, you can customize Oh My Zsh by editing the `~/.zshrc` file. Open it with your favorite text editor:

   ```bash
   nano ~/.zshrc
   ```

   You can change the theme, plugins, and other settings in this file. For example, to change the theme to "agnoster", find the line that sets the theme and change it to:

   ```bash
   ZSH_THEME="agnoster"
   ```

5. **Apply Changes:**

   After making changes to `~/.zshrc`, apply them by restarting your terminal or sourcing the file:

   ```bash
   source ~/.zshrc
   ```

By following these steps, you will have Oh My Zsh installed and configured on your Linux system.