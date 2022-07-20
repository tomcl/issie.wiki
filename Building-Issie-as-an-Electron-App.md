## Introduction

1. Issie uses a build for Electron which incorporates Fable Compiler to turn F# `.fs` files into javascript `.fs.js` files that are then used as input to a fairly standard electron build.
2. The build has two forms: development and production
    * Development: the app is run with *Hot Module Reloading" (HMR) so that source code changes can be seen and tested in a running application quickly
    * Production: the javascript files and other assets are packaged with a Chromium browser and published as a zippable directory with a top-level executable file that runs the Electron app.
    * Production (and development) build should run cross-platform, on all of win64, macos, linux. In theory mac M1 (arm64) is also build target although since M1 macs can run old macos apps this is not a requirement.
3. The build takes javascript files defining two separate processes (main and renderer) and bundles them to make single javascript files (`index.js`, `renderer-index.js`). These processes are similar to, and built in the same way, as node web back-end (`main.fs`) or front-end (`renderer.fs`) processes.
4. The initial install for the build has as prerequisites [.Net SDK](https://dotnet.microsoft.com/en-us/download) (latest) and [Node.js](https://nodejs.org/en/download/) (latest LTS), and involves a script that downloads and installs 3 distinct set of items:
    * Dotnet build tools installed using dotnet (`./dotnet-tools.json`)
    * Dotnet packages installed using `paket`  (`./paket.dependencies`)
    * Node packages installed using `npm` (`package.json`)
        * Node packages can either be used in the running javascript app, or *only used* in the build code

## Keeping build logic cross-platform

- build.fsx targets and package.json scripts. How these files work. Why both are needed. What is required *before* `build.fsx` and how is it run on different platforms.

In order to have an uncomplicated and maintanable build process, all the tools used for the build can run in all 3 main Operating Systems: Windows, MacOs, and Linux. These tools are: [.Net SDK](https://dotnet.microsoft.com/en-us/download) (latest) and [Node.js](https://nodejs.org/en/download/) (latest LTS).

The master repository includes a build script (`build.cmd` for Windows or `build.sh` for MacOS/Linux) which runs the following 3 commands:

1. `dotnet tool restore` &rarr; Installs the `.NET` build tools specified in `./dotnet-tools.json` &rarr; `fable`, `fake`, and `paket`
2. `dotnet paket install` &rarr; Installs all `.NET` packages specified in `./paket.dependencies`
3. `dotnet fake build -t %*` &rarr; Runs the main build script, using `fake`, with the following 5 targets:
   1. `CleanFableJS` &rarr; Deletes all `.fs.js` and `.fs.js.map` files produced by Fable
   2. `CleanDev` &rarr; Deletes all files under the `./dist` directory
   3. `DotnetRestore` &rarr; Runs `dotnet restore issie.sln` which restores the issie solution file
   4. `NpmInstall` &rarr; Runs `npm install` to install all node packages specified in `package.json`
   5. `Dev` &rarr; Runs `npm run dev` which corresponds to the `dev` script of `package.json` (see below) which transpiles the code to JavaScript using `Fable`, bundles the JS files into a single file using `Webpack`, and starts the `Electron` Application under development mode (i.e. with **HMR enabled**) 

The code snippet below includes all the node scripts

```json
"scripts": {
    "clean-dev-mac": "sudo killall -9 node && sudo killall -9 dotnet && sudo killall -9 issie",
    "clean-dev-win": "taskkill /f /im node.exe && taskkill /f /im dotnet.exe && taskkill /f /im issie.exe",
    "compile": "dotnet fable src/Main -s && dotnet fable src/Renderer -s",
    "dev": "dotnet fable watch src/Main -s --run npm run devrenderer",
    "devrenderer": "dotnet fable watch src/Renderer -s --define ASSERTS --run npm run start",
    "start": "cross-env NODE_ENV=development node scripts/start.js",
    "build": "cross-env NODE_ENV=production node scripts/build.js",
    "pack": "npm run compile && npm run build && electron-builder --dir",
    "dist": "npm run compile && npm run build && electron-builder",
    "buildonly": "electron-builder",
    "compile-sass": "cd src/renderer/scss && node-sass main.scss main.css"
}
```

After all tools have been installed, the developer only needs to run `npm run dev` from the terminal of his choise to compile and run ISSIE under development mode.

## Configuring the build

### Webpack

`Webpack` needs careful configuration so that all `.fs.js` (produced by Fable), `.css` (styling sheets), and `.fs.js.map` (sourcemaps) files are bundled appropriately into a single `index.js` and `renderer-index.js` file. Given the different use of `Main` and `Renderer`, they are configured differently in `./webpack.config.main.js` and `./webpack.config.renderer.js`.

 
### Development (with HMR) Mode


ISSIE runs under devolpement mode using the `npm run dev` script (see `package.json` scripts above) which runs:
1. The Fable Compiler in `watch` mode (used for HMR)
2. `./scripts/start.js`: Runs the Webpack Bundler and starts a development server on port 9000 using `webpack-dev-server` npm package. As soon as Webpack has bundled all files, `Electron` is started to display the application.  

The Hot-Module-Reloading (HMR) process is:
- Fable under `watch` mode: as soon as it detects a change in a `.fs` file it re-compiles only the specific file (and other affected files by the change), producing new `.fs.js` files
- `Webpack-dev-server`: detects the changes in the `.fs.js` files and re-bundles the changed files without losing the application's state (as it would happen in the case of a full reload). 


### Production Mode

The ISSIE application (`.exe` or `.dmg`) is produced using the `npm run dist` script (see `package.json` scripts above), which runs:
1. The Fable Compiler: all F# files get transpiled to JavaScript
2. `./scripts/build.js`: Runs webpack to Bundle Main and Renderer to `index.js` and `renderer-index.js`
3. `Electron-builder`: Builds the (platform-specific) distributable in the `./dist` directory       

### Electron Builder

`Electron-builder` is configured in `package.json` under the `"build"` property where the source of `index.js` and `renderer-index.js`, the name of the application, and some special instructions per OS are specified.
   ```json
    "build": {
    "appId": "ISSIE",
    "files": [
      "build/**/*"
    ],
    "extraFiles": [
      {
        "from": "static",
        "to": "resources/static",
        "filter": [
          "**/*"
        ]
      }
    ],
    "appx": {
      "applicationId": "ISSIE"
    },
    "win": {
      "icon": "public/icon.ico",
      "target": "zip"
    },
    "linux": {
      "icon": "public/icon.png",
      "target": "zip"
    },
    "mac": {
      "icon": "public/icons/icon.icns",
      "target": {
        "target": "default",
        "arch": [
          "x64",
          "arm64"
        ]
      }
    }
   ``` 


## Development Environment

- Dev tools. Source maps and how to use. DOM explorer and how to use

After running `npm run dev`, the Electron App will be launched in Development mode. The "developement app" is identical to the app produced by electron builder (.exe or .dmg) with one difference: access to Development Tools.

By clicking `View` => `Toggle Dev Tools` (or using the shortcut `Ctrl+Shift+I`) the Chromium Developer Tools open on the right-hand side of the app, giving you access to the Console and the DOM element inspector. In the console tab you can see all the messages written (logged) to the console by the `console.log()` Method (or `printfn` in F#). In the elements tab, you can inspect the produced HTML code for the whole app, or for the specific element you are interested in, by using the element selector option.

Source-maps are also configured in ISSIE. A source map is **a file that maps from the transformed source to the original source**, enabling the browser to reconstruct the original source and present the reconstructed original in the debugger. In other words, assuming there is an error in the renderer process, instead of getting an error message directing you somewhere in the 100.000 line `renderer-index.js` bundled file, you get an error message referencing the original `.fs` file, function name, and line where the error is located. Source maps are used for:
   - bundled `renderer-index.js` => original `.fs.js` files
   - `.fs.js` files => f# source files (`.fs`)


### Setup Notes on Windows

### Setup Notes on Linux

### Setup Notes on Macos

## NPM

PENDING

How `package.json` works. npm commands to used to change and update modules. Security issues and how to deal with them.