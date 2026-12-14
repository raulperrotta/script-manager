# Script Manager
#### Video Demo: [YouTube Link](https://www.youtube.com/watch?v=VIDEO_ID)
[![Watch Demo](script_manager.png)](https://www.youtube.com/watch?v=VIDEO_ID)

## Description

Script Manager is a Python Command Line Interface (CLI) application for organizing, verifying, and running single file `.py` (Python), `.ps1` (PowerShell), and `.sh` (Bash) scripts from a portable device such as a USB flash drive.

Running scripts directly from removable media across multiple machines has two practical problems: script files can be altered between sessions, accidentally or deliberately, and execution history is lost upon switching hosts. Script Manager aims to address both by recording file hashes on registration, verifying those hashes before every execution, and maintaining an audit trail of every script related action.

### Key Features
- **Script Library Organization:** Displays your registered scripts in a structured list that shows their live run state and the last execution timestamp recorded by the application.

- **Integrity Checks:** Computes a SHA-256 hash for each script upon registration, and checks the file before execution, flagging scripts that fail the check as `Modified` instead of running them blindly.

- **Script Execution:** Launches registered scripts using `subprocess.Popen`, keeps track of created processes, and terminates them on application exit to avoid leaving orphaned background tasks.

- **Event Logging:** Records script registration, modifications, and executions along with `timestamp`, `host_name`, and `host_id`. Both in a SQLite database (`script_manager.db`) as well as text logs (`run_logs.txt` and `app_logs.txt`).

- **Portability:** It is built only using Python's standard library in order to be able to run on any machine with Python installed, without needing a virtual environment or third party package installs.

## Setup & Usage
### Run the Application
Start the application by using `main.py` or `run.bat` (Windows).

The `data` folder, its subfolders, the `database` and `.txt` files will be generated the first time you run the application.

### Add a Script
* Place your script file inside the `root/data/scripts` directory.
* Inside the application select `Manage` > `Add`.
* Enter the `filename` with its extension.
* Enter a `name` for the selected script.
* Select a script `type`.
* Enter a `description` for your script.
* Confirm the entry.

Upon confirmation a folder with the script `name` will be created inside `root/data/scripts` and the file will be moved into that folder automatically.

### View Logs

Selecting the `Logs` option will display a log table detailing script execution history with `timestamp`, `host_name`, and `host_id`.
Here you can select `Open TXT` to see the `.txt` file with all the information, or `View App Logs`.

`View App Logs` displays a history of script registration and edit events with their `timestamp`, this log table also features a `Open TXT` option.

### Sort List

Inside the application select `Manage` > `Sort`.

Here you can select among different sorting styles for your scripts:

`ID`, `Name`, `Platform`, `Type`, `Status` and `Last Run`

Selecting the style that is already in use will reverse the sorting order.
Any changes on sorting style are saved to `config.ini` and kept in future sessions.

### Script Selection

Inside the application select `Manage` > `Select` > script `ID`.
Here you will be able to interact with your selected registered script.

`Run` will let you execute the script as long as it is not already running, it passes the hash check, and it remains in the registered directory.
Selecting `Run` on an already running script will give you the option to stop the process.

`Edit` will let you adjust your registered script by changing the `Name`, `Description` or `Type`. You can opt to rehash the script in case you made intended modifications to it with `Rehash`. And you can `Archive` the script to permanently hide it from the list in case you no longer have a use for it. For auditing purposes, the `ID` is not freed up upon archiving a script.

`Script Logs` will show you the execution history with `timestamp`, `host_name`, and `host_id` for the selected script.

`Open` will open the selected script in a text editor to facilitate editing or review, the application prompts to rehash the script if it detects modifications after opening it.

## Project Architecture
The application is divided into three core layers.
The `bootstrap` layer, which manages the application initialization and file validation.
The `menus` layer, which manages drawing on the console view using the digested data it is given.
And the `logic` layer, which manages all the active actions such as loading and editing the database, hashing files, managing inputs and running scripts.

```
Root:
│   .gitignore
│   config.ini
│   main.py
│   README.md
│   run.bat
│   script_manager.png
│
├───data
│   │   script_manager.db
│   │
│   ├───logs
│   │       app_logs.txt
│   │       run_logs.txt
│   │
│   └───scripts
│
└───script_manager
    │   __init__.py
    │
    ├───bootstrap
    │       bootstrap.py
    │       config_loader.py
    │       db_checker.py
    │       directory_checker.py
    │       file_checker.py
    │       __init__.py
    │
    ├───logic
    │       data_builder.py
    │       data_models.py
    │       db_loader.py
    │       integrity_checker.py
    │       log_creation.py
    │       file_opening.py
    │       script_entry_editing.py
    │       script_entry_creation.py
    │       script_exe.py
    │       set_sort_style.py
    │       user_input.py
    │       __init__.py
    │
    └───menus
            menu_actions.py
            screen_bodies.py
            screen_content.py
            screen_controller.py
            screen_render.py
            __init__.py
```

Note: The `data` directory and subfolders, SQLite database, and `.txt` log files are generated automatically on first launch.

## File Breakdown

### Root Files

- `main.py`

Serves as the application entry point. Initializes runtime state, executes the main menu loop, and terminates any active child script processes cleanly on exit.

- `config.ini`

Defines application metadata, sort preferences, supported script extensions, and paths for `data`, `scripts`, `logs` folders, and database/log files.
Uses `ExtendedInterpolation` references so log and database file paths resolve from their parent directory settings.

- `run.bat`

Provides a Windows launcher that switches into the application directory and runs `main.py`.
Includes a `pause` at the end so console output or errors remain visible before the window closes.

### Bootstrap Layer

- `bootstrap.py`

Coordinates startup initialization by calling for the validation and loading of `config.ini` and the `database` files.
Returns the shared `app_data` dictionary containing `config`, `scripts`, `run_logs`, and `app_logs`.

- `config_loader.py`

Loads `config.ini` with `ExtendedInterpolation` and validates required sections and options against `CONFIG_FORMAT`.
Tests resolution across all sections and options at startup, exiting with an error if anything is missing or malformed.

- `db_checker.py`

Validates the `database` by comparing it with the stored `SCHEMA`, making sure that every expected table, column name, and base column type is present before the app uses it.
Creates the SQLite database with its tables when the file does not exist in the specified path.

- `directory_checker.py`

Verifies the existence of configured folder paths, creating any missing directories and parent folders in the process.
Exits with an `error` if a configured folder path exists as a non directory file.

- `file_checker.py`

Calls for the validation of the `database` using the stored `SCHEMA`. Creates any missing `.txt` files. Exits if an unsupported file type or undefined database key is encountered.

### Menus Layer

- `screen_controller.py`

Runs the interactive CLI view loop by resolving the current `body` and `menu` from state, and reading user `input`.
Dispatches the selected menu action with `state`, `app_data`, `BODIES`, and `MENUS`.

- `menu_actions.py`

Implements screen navigation and user actions. Updates `state` and calls into the logic layer to persist changes and refresh views.

- `screen_bodies.py`

Builds screen specific body data using `data_builder` and `state` information. Returns the corresponding data so `screen_render` can use it to draw the view.

- `screen_content.py`

Defines the `BODIES`, mapping from body keys to `screen_bodies` builders. Maps the `MENUS` configuration for each screen, tying menu labels with action calls.

- `screen_render.py`

Clears the console view and redraws it using the current `BODY` and `MENU` data. Manages the view style and parameters.
Runs `check_script_process` and `set_script_status` on each render to keep the displayed information accurate.

### Logic Layer

- `data_builder.py`

Projects active scripts information into display dictionaries and sorts them according to `config.ini`.
Filters and sorts `run_logs` and `app_logs`, capping results based on active script count, with a minimum of 10.

- `data_models.py`

Defines `CONFIG_FORMAT` and `SCHEMA` for configuration file validation and SQLite table creation and verification.
Defines the `Script`, `RunLog`, and `AppLog` dataclasses, including runtime only `status` and `process` fields on Script.

- `db_loader.py`

Queries `scripts`, `run_logs`, and `app_logs` via `Loader` and converts rows into `Script`, `RunLog`, and `AppLog` instances with typed fields. Defines each script status by checking path, hash and subprocess.

- `file_opening.py`

Opens scripts or `.txt` log files using OS appropriate commands (Notepad on Windows, open on macOS, xdg-open on other platforms).
Blocks the application console with `subprocess.run` when opening a script, and launches in a non blocking way with `subprocess.Popen` when opening log files.

- `integrity_checker.py`

Reads a file from a path and computes its hexadecimal `SHA-256` value through `hashlib.sha256`.
Used during script registration, status checks, and rehashing to detect file changes.

- `log_creation.py`

Appends new `AppLog` and `RunLog` records to runtime memory lists, SQLite tables, and `app_logs.txt` or `run_logs.txt`.
Also increments a script `run_count` and updates its `last_run` timestamp in both memory and the scripts table when a run is logged.

- `script_entry_creation.py`

Guides new script registration through `file`, `name`, `type`, `description`, and `confirmation` prompts, held in temporary state until confirmation and removed if the new entry is cancelled.
On confirmation it moves the file into `data/scripts/<name>/`, assigns `platform` and `SHA-256` hash, inserts the record into SQLite, and logs the event in `app_logs`.

- `script_entry_editing.py`

Updates a script field in memory and in the SQLite scripts table, then logs an `EDIT` event with `new_app_log`.
On `name` change `update_path` is used to move the script directory and update its stored relative path in memory and SQLite.

- `script_exe.py`

Builds platform specific launch arguments and starts the process via `subprocess.Popen`.
Tracks active processes of executed scripts and provides `check_script_process` and `end_script_process`.

- `set_sort_style.py`

Updates `sort_style` when a new sorting option is chosen, or toggles `sort_reverse` when the active style is selected again.
Applies the selection to the in memory config object, and writes the updated setting back to `config.ini`.

- `user_input.py`

Provides validated input prompts for menu choices, script selection, sorting options, script creation fields, and confirmations. Manages the validation messages if the input does not pass the specified requirements.

## Libraries Used
### Standard Libraries

- [sys](https://docs.python.org/3/library/sys.html)
- [pathlib](https://docs.python.org/3/library/pathlib.html)
- [sqlite3](https://docs.python.org/3/library/sqlite3.html)
- [datetime](https://docs.python.org/3/library/datetime.html)
- [dataclasses](https://docs.python.org/3/library/dataclasses.html)
- [hashlib](https://docs.python.org/3/library/hashlib.html)
- [os](https://docs.python.org/3/library/os.html)
- [shutil](https://docs.python.org/3/library/shutil.html)
- [subprocess](https://docs.python.org/3/library/subprocess.html)
- [socket](https://docs.python.org/3/library/socket.html)
- [uuid](https://docs.python.org/3/library/uuid.html)
- [configparser](https://docs.python.org/3/library/configparser.html)

### External Libraries
No third party libraries are used in this project.