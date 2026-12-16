<img width="1226" height="783" alt="powershell_TcmvajlgdK" src="https://github.com/user-attachments/assets/40133fc2-8ffd-4c75-97e3-7eb176c0b1f2" />

# Noesis Modern UI

Noesis Modern UI is a redesigned front end for the original Noesis asset viewer and converter. It adds a cleaner dark interface, searchable file browser, modern buttons, drag-and-drop support, and direct shortcuts to Noesis plugins and scenes.

The update does **not** replace or modify `Noesis.exe`, `Noesis64.exe`, plugins, or format handlers. The original Noesis engine continues to handle previews, conversions, exports, models, textures, animations, archives, and audio.

## Requirements

- Windows 10 or Windows 11
- Windows PowerShell 5.1 or newer
- An existing Noesis installation containing `Noesis.exe` or `Noesis64.exe`

No internet connection, Python installation, PyInstaller, or PS2EXE module is required.

## Installation

1. Close Noesis.
2. Extract every file from `Noesis_Modern_UI_Update.zip`.
3. Copy the extracted files into the main Noesis folder beside:
   - `Noesis.exe`
   - `Noesis64.exe`
   - the `plugins` folder
4. Run `Install_Modern_UI.bat` once.
5. Start the interface with the new **Noesis Modern** desktop shortcut or `Launch_Noesis_Modern.bat`.

## Build the EXE

Run:

```text
Build_Noesis_Modern_EXE.bat
```

The offline builder creates:

```text
Noesis_Modern.exe
```

The modern PowerShell UI is embedded inside the generated EXE. Keep `Noesis_Modern.exe` in the main Noesis folder so it can find the original Noesis executables, plugins, and scenes.

The builder uses the C# compiler included with Windows PowerShell and .NET Framework. It does not download anything.

## Interface

### Asset Browser

- Choose an asset folder with **Browse Folder**.
- Search by filename or extension using the search field.
- Enable **Include subfolders** to index nested folders.
- Sort the file list by selecting a column heading.
- Double-click an asset to open it in Noesis.

### Selected Asset panel

The right panel displays:

- Filename
- File type
- File size
- Last modified date

Use **Preview / Convert** to open the selected asset in the original Noesis engine.

### Drag and drop

- Drop a folder onto the window to browse it.
- Drop a file onto the window to browse its folder and open the file in Noesis.
- You can also drag a file onto `Noesis_Modern.exe` after building it.

### Engine selection

The modern interface uses `Noesis64.exe` by default.

Use **Switch to 32-bit** when:

- A legacy plugin is available only in 32-bit form.
- A format works in `Noesis.exe` but not `Noesis64.exe`.
- You are troubleshooting a plugin-specific issue.

The selected engine and last browsed folder are remembered automatically.

### Quick access

- **Plugins** opens the active `plugins` folder.
- **Scenes** opens the Noesis `scenes` folder.
- **Open Location** selects the current asset in Windows Explorer.
- **Copy Path** copies the complete asset path.
- **Launch Original Noesis** opens the standard Noesis interface without selecting a file.

## Included files

| File | Purpose |
|---|---|
| `Noesis_Modern_UI.ps1` | Modern WPF interface source |
| `Launch_Noesis_Modern.bat` | Starts the modern interface directly |
| `Install_Modern_UI.bat` | Verifies installation and creates a desktop shortcut |
| `Build_Noesis_Modern_EXE.ps1` | Offline EXE compiler |
| `Build_Noesis_Modern_EXE.bat` | Easy launcher for the EXE compiler |
| `MODERN_UI_README.txt` | Short plain-text instructions |
| `README.md` | Complete documentation |

## Troubleshooting

### The modern window does not open

Confirm that the update files are in the main Noesis folder and run:

```text
Launch_Noesis_Modern.bat
```

The command window will display any startup error.

### PowerShell execution is blocked

Always start the interface with `Launch_Noesis_Modern.bat`. It applies the execution-policy bypass only to that launch and does not change the computer's permanent PowerShell policy.

### Noesis executable was not found

Move the update files or generated `Noesis_Modern.exe` into the folder containing `Noesis.exe` or `Noesis64.exe`.

### A model or texture will not open

Try switching between the 64-bit and 32-bit engines. Confirm that the required format plugin is installed in the matching plugin folder:

- 32-bit: `plugins`
- 64-bit: `plugins\x64`

### The EXE builder fails

Verify that:

- `Build_Noesis_Modern_EXE.bat`, `Build_Noesis_Modern_EXE.ps1`, and `Noesis_Modern_UI.ps1` are in the main Noesis folder.
- Windows PowerShell and .NET Framework are enabled.
- An older `Noesis_Modern.exe` is not currently running.

Delete the old EXE if necessary, then run the builder again.

## Restore the original interface

The original interface is always available by launching `Noesis.exe` or `Noesis64.exe` directly.

To remove the modern interface, delete only these files:

- `Noesis_Modern.exe`
- `Noesis_Modern_UI.ps1`
- `Launch_Noesis_Modern.bat`
- `Install_Modern_UI.bat`
- `Build_Noesis_Modern_EXE.ps1`
- `Build_Noesis_Modern_EXE.bat`
- `MODERN_UI_README.txt`
- `README.md`

Do not delete the original Noesis executables or plugin folders.

## Safety

Noesis Modern UI only browses files and passes the selected path to the original Noesis executable. It does not alter an asset unless you explicitly export or convert it using Noesis.
