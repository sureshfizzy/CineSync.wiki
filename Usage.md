# Usage Guide

## Running CineSync

### Linux
```bash
python3 CineSync.py
```

### Windows
```bash
python CineSync.py
```

## Main Menu Options

1. **Edit .env file**
   - Update basic configurations
   - Modify paths, API keys, and advanced settings

2. **Full Library Scan**
   - Comprehensive library scanning
   - Creates symlinks for all media files
   - Organizes by season and collection

3. **Real-Time Monitoring** (Added along with main script. Not needed anymore)
   - Automatically track library changes
   - Configurable scan interval
   - Creates symlinks for new files

4. **Remove Broken Symlinks**  (Added along with main script. Not needed anymore)
   - Clean up invalid symbolic links
   - Helps maintain a tidy library

5. **TMDB Renamer** (Added along with main script. Not needed anymore)
   - Rename files using TMDb metadata
   - Standardize file naming conventions

Here's an improved version of the instructions with better formatting and clarity:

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
```

### Key Improvements:
- **Clear sectioning**: I separated each platform (Linux and Windows) for clarity.
- **Improved command formatting**: I made sure the commands were presented in code blocks for better readability.
- **Auto-select explanation**: I expanded the explanation of `--auto-select` to clarify its purpose and how it improves the process.

## Best Practices

- Always backup your library before first use
- Start with a small test directory
- Verify symlink creation
