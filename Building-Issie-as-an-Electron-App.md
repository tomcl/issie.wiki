## Introduction

1. Issie uses a build for Electron which incorporates Fable Compiler to turn F# `.fs` files into javascript `.js.js` files that are then used as input to a fairly standard electron build.
2. The build has two forms: development and production
    * Development: the app is run with *Hot Module Reloading" (HMR) so that source code changes can be seen and tested in a running application quickly
    * Production: the javascript files and other assets are packaged with a Chromium browser and published as a zippable directory with a top-level executable file that runs the Electron app.
    * Production (and development) build should run cross-platform, on all of win64, macos, linux. In theory mac M1 (arm64) is also build target although since M1 macs can run old macos apps this is not a requirement.
3. The build takes javascript files defining two separate processes (main and renderer) and bundles them to make single javascript files (`main.js`, `renderer.js`). These processes are similar to, and built in the same way, as node web back-end (`main.fs`) or front-end (`renderer.fs`) processes.
4. The initial install for the build has as prerequisites [.Net SDK](https://dotnet.microsoft.com/en-us/download) (latest) and [Node.js](https://nodejs.org/en/download/) (latest LTS), and involves a script that downloads and installs 3 distinct set of items:
    * Dotnet build tools installed using dotnet (`./dotnet-tools.json`)
    * Dotnet packages installed using `paket`  (`./paket.dependencies`)
    * Node packages installed using `npm` (`package.json`)
        * Node packages can either be used in the running javascript app, or *only used* in the build code

## Keeping build logic cross-platform

build.fsx targets and package.json scripts. How these files work. Why both are needed. What is required *before* `build.fsx` and how is it run on different platforms.

## Configuring different versions of the build

dev and production differences and how they are configured. How to configure main and renderer processes. How to configure Webpack and electron-builder.

## Hot Module Reloading
How does it work? How is it configured? Issie re source maps and reload times. Options.

## Development Environment

Dev tools. Source maps and how to use. DOM explorer and how to use

### Setup Notes on Windows

### Setup Notes on Linux

### Setup Notes on Macos

## NPM

How `package.json` works. npm commands to used to change and update modules. Security issues and how to deal with them.
