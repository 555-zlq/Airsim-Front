# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **Blocks environment** for AirSim - a lightweight Unreal Engine 4.27 project used for testing and development. AirSim is a simulator for drones, cars, and other autonomous vehicles, built as an Unreal Engine plugin. The Blocks environment is designed to be minimal in size for faster compilation and iteration.

**Important**: This project is part of the larger AirSim repository located at `F:\AirSim\`. The AirSim plugin code lives in the parent repository, and this Blocks project is one of several sample environments that use the plugin.

## Architecture

### Project Structure
- **Plugins/AirSim/** - The AirSim plugin (synced from `F:\AirSim\Unreal\Plugins\AirSim`)
- **Source/Blocks/** - Minimal Unreal project source code
  - `Blocks.Build.cs` - Build configuration
  - `Blocks.Target.cs` - Editor target configuration
  - `BlocksEditor.Target.cs` - Editor build target
- **Content/** - Unreal assets and maps
  - `FlyingCPP/Maps/FlyingExampleMap` - Default startup map
- **Config/** - Unreal Engine configuration files

### Key Concepts
- AirSim is designed as an **Unreal Engine plugin** that cannot run standalone
- The plugin provides vehicle simulation (drones/cars), sensors, and APIs
- This Blocks project is an "environment" that hosts the AirSim plugin
- The plugin is built separately and deployed to Unreal projects

## Development Workflow

### Prerequisites
- **Unreal Engine 4.27** (installed via Epic Games Launcher)
- **Visual Studio 2022** with Desktop Development with C++ and Windows 10 SDK 10.0.19041
- **x64 Native Tools Command Prompt for VS 2022** for running build commands

### Standard Development Cycle

When making changes to AirSim plugin code:

```batch
REM From AirSim root directory (F:\AirSim\)
git pull
build.cmd

REM Navigate to Blocks environment
cd Unreal\Environments\Blocks
update_from_git.bat
start Blocks.sln
```

After making changes in Visual Studio and testing:

```batch
REM From Blocks directory
update_to_git.bat

REM From AirSim root
build.cmd
```

### Key Commands

**From Blocks directory (`F:\AirSim\Unreal\Environments\Blocks\`):**

- `update_from_git.bat [AirSimPath]` - Syncs AirSim plugin from main repo to this project. Copies `Unreal\Plugins\AirSim` and `AirLib` from AirSim root, then runs clean.bat and GenerateProjectFiles.bat. Default AirSimPath is `..\..\..\`

- `update_to_git.bat` - Syncs changes from this project back to AirSim repo (reverse of update_from_git)

- `clean.bat` - Removes intermediate build files and cached data

- `GenerateProjectFiles.bat` - Regenerates the Visual Studio .sln file. Run this after adding new files or after clean.bat

- `package.bat [OutputPath] [UEToolPath] [UEVersion]` - Packages the project for distribution. Default output: `D:\AirSimBuilds`, Default UE version: 4.24

**From AirSim root (`F:\AirSim\`):**

- `build.cmd` - Builds the AirSim plugin and prepares it in `Unreal\Plugins` folder. Must be run from x64 Native Tools Command Prompt for VS 2022

### Building and Running

1. Open `Blocks.sln` in Visual Studio 2022
2. Set `Blocks` as startup project
3. Set build configuration to `DebugGame_Editor` or `Development_Editor` with `Win64` platform
4. Press F5 to build and launch Unreal Editor
5. Press Play button in Unreal Editor to start simulation

### Important Notes

- **Always run commands from x64 Native Tools Command Prompt for VS 2022**, not regular command prompt
- If changes don't appear after building, make a trivial edit to a file like `AirSimGameMode.cpp` to force Unreal Build System to recognize changes
- When adding new files, close Visual Studio, add the file, run `GenerateProjectFiles.bat`, then reopen the solution
- After updating plugin with `update_from_git.bat`, always run `clean.bat` and `GenerateProjectFiles.bat` before opening the solution

## Settings and Configuration

### settings.json Location
AirSim looks for settings in this order:
1. Path specified by `-settings` command line argument
2. JSON passed directly via `-settings` argument
3. In the executable folder
4. In the launch directory
5. `~/Documents/AirSim/settings.json` (default)

### Vehicle Selection
Edit `~/Documents/AirSim/settings.json`:
- For multirotor: `"SimMode": "Multirotor"` (default)
- For car: `"SimMode": "Car"`
- For computer vision mode: `"SimMode": "ComputerVision"`

### Default Map
The default startup map is configured in `Config/DefaultEngine.ini`:
- `EditorStartupMap=/Game/FlyingCPP/Maps/FlyingExampleMap`
- `GameDefaultMap=/Game/FlyingCPP/Maps/FlyingExampleMap`

## Common Issues

### "Unreal Build System doesn't recognize my changes"
Make a trivial edit to a file that uses Unreal headers (like adding/removing a blank line in any .cpp file with Unreal includes) to force rebuild.

### "Added new file but it's not in the solution"
Close Visual Studio, run `GenerateProjectFiles.bat`, then reopen the solution.

### "Plugin changes not appearing"
Ensure you've run `update_from_git.bat` followed by `clean.bat` and `GenerateProjectFiles.bat`.

### "Build fails with VS version error"
Must use Visual Studio 2022 and run from x64 Native Tools Command Prompt for VS 2022.

## API and Programmatic Control

AirSim exposes RPC APIs for programmatic control:
- **Python Client**: Located at `F:\AirSim\PythonClient\`
- **C++ APIs**: Available in AirLib
- **Default API port**: 41451
- APIs allow image capture, vehicle control, sensor data retrieval, etc.

## Additional Resources

- Main AirSim documentation: https://microsoft.github.io/AirSim/
- AirSim GitHub: https://github.com/microsoft/AirSim
- Development workflow details: `F:\AirSim\docs\dev_workflow.md`
- Settings documentation: `F:\AirSim\docs\settings.md`
