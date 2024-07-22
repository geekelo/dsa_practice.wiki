You can download and install **pgAdmin** from the terminal using various package managers depending on your operating system. Here’s how to do it for macOS, Linux, and Windows.

### For macOS

1. **Install Homebrew** (if not already installed):
   Homebrew is a package manager for macOS. If you don’t have it installed, you can install it with the following command:

   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Install pgAdmin Using Homebrew**:
   Once Homebrew is installed, you can install pgAdmin with:

   ```sh
   brew install --cask pgadmin4
   ```

3. **Open pgAdmin**:
   You can now open pgAdmin from the Applications folder or by typing:

   ```sh
   open -a pgAdmin\ 4
   ```

### For Linux

1. **Add the pgAdmin Repository**:
   The steps might vary slightly depending on your distribution. For Ubuntu, you can follow these steps:

   ```sh
   # Add the repository
   curl https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo apt-key add -
   echo "deb https://ftp.postgresql.org/pub/pgadmin/pgadmin4/debian/ bionic pgadmin4" | sudo tee /etc/apt/sources.list.d/pgadmin4.list

   # Update package lists
   sudo apt-get update
   ```

2. **Install pgAdmin**:
   You can install pgAdmin with:

   ```sh
   sudo apt-get install pgadmin4
   ```

   Choose the appropriate package:
   - `pgadmin4` for the desktop version.
   - `pgadmin4-web` for the web version.

3. **Open pgAdmin**:
   - For the desktop version, you can open it from the application menu or type `pgadmin4` in the terminal.
   - For the web version, you can access it by opening a web browser and going to `http://localhost/pgadmin4`.

### For Windows

1. **Download pgAdmin Using PowerShell**:
   You can download the pgAdmin installer using PowerShell. Run the following commands to download and install pgAdmin:

   ```powershell
   # Download the installer
   Invoke-WebRequest -Uri https://ftp.postgresql.org/pub/pgadmin/pgadmin4/v6.12/windows/pgadmin4-6.12-x64.exe -OutFile pgadmin4-6.12-x64.exe

   # Run the installer
   Start-Process -FilePath .\pgadmin4-6.12-x64.exe -ArgumentList '/SILENT' -Wait
   ```

2. **Open pgAdmin**:
   After installation, you can open pgAdmin from the Start Menu.

By using these commands, you can install pgAdmin directly from the terminal or command line on macOS, Linux, or Windows.