# Usage Guide

## Running CineSync on Local Systems without docker

**Note:** All menu option features are fully configurable through the `.env` file. If you're using Docker, ensure that the configurations are set correctly within the `.env` file before pulling your Docker images. RTM (RealTime-Monitor) will be started automatically once the full scan is completed.

CineSync provides a user-friendly interface for managing your debrid library. Upon running the script, you'll be presented with a main menu where you can choose from various options.

### Linux
```bash
python3 CineSync.py
```

### Windows
```bash
python CineSync.py
```

![Main Menu](Screenshots/main_menu.png)

- **1) Edit .env file:** Update Basic Configurations in this file.

- **2) Full Library Scan:** Perform a comprehensive scan of your entire library.

<div style="display: flex; justify-content: space-between;">
  <img src="Screenshots/Full_Library_Scan.png" alt="Full_Scan" width="400"/>
  <img src="Screenshots/Full_Scan_OP.png" alt="Full_ScanOP" width="400"/>
  <img src="Screenshots/Full_Scan_OP2.png" alt="Full_ScanOP2" width="400"/>
  <img src="Screenshots/Full_Scan_OP3.png" alt="Full_ScanOP3" width="400"/>
</div>

- **3) Remove Broken Symlinks :** Identify and remove broken symbolic links within your library.

- **4) Exit:** Quit the CineSync application.

# Single File/Folder Symlink Creation

## Linux

To create a symlink for a single media file or folder, run the following command:

```bash
python3 MediaHub/main.py "/path/to/your/media/file"
```

## Windows

On Windows, use the following command:

```bash
python MediaHub/main.py "/path/to/your/media/file"
```

## Auto-Selection for TMDB/IMDB

If you want to automatically select the best match from **TMDB** or **IMDB**, you can use the `--auto-select` flag at the end of the command. This flag will automatically pick the first best approach.

```bash
python3 MediaHub/main.py "/path/to/your/media/file" --auto-select
```

This will save you time by letting the script automatically choose the most relevant option.

### Key Improvements:
- **Clear sectioning**: I separated each platform (Linux and Windows) for clarity.
- **Improved command formatting**: I made sure the commands were presented in code blocks for better readability.
- **Auto-select explanation**: I expanded the explanation of `--auto-select` to clarify its purpose and how it improves the process.

## Best Practices

- Always backup your library before first use
- Start with a small test directory
- Verify symlink creation
