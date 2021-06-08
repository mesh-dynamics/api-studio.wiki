UI code under `cube-ui` folder has two components, so it can be debugged in two different sets.

## Starting the project:
1. Clone the repo
`git clone https://github.com/cube-io-corp/meshd-complete .`
2. if already cloned, get latest changes from repo
`git pull`
3. Open UI project in visual Studio code
4. Install npm packages
`npm install`
5. Run Web version
`npm start`
6. Run Devtool version
`npm run dev`

## Debug UI in web:
1. Run Web version
`npm start`
2. Open website `http://localhost:3006` in browser
3. Open developer mode/inspect tool from menu

## Debug UI in web:
Please ensure any devtool version is not running before below steps.
1. Run Web version
`npm run dev`
2. It should automatically open the devtool.
3. Open developer tool from menu

## Debug Electron code
The folder `src/electron` contains NodeJS code for electron ipc process. It can be debugged as NodeJS service. Before debugging NodeJS process, you need to build latest devtool 
1. Build latest UI
`npm run build:electron:js:dev`
2. Add following debug configuration under `.vscode/launch.json` if not present:
```js
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug Main Process",
            "type": "node",
            "request": "launch",
            "cwd": "${workspaceRoot}",
            "runtimeExecutable": "${workspaceRoot}/node_modules/.bin/electron",
            "program": "${workspaceRoot}/src/electron/electron-main.js"
         }
    ]
}
````
3. Put a breakpoint in `src/electron/electron-main.js`
4. Launch `Debug Main process` from Visual Studio Code > Run or Debug option
5. It should launch a Devtool UI and you should be able to debug the NodeJS process of electron.

## Logs for Devtool
Devtool logs for APIs, requests and internal processing are at following locations:

**Mac:** `~/Library/Logs/Mesh Dynamics`

**Windows:** `C:\Users\<Username>\AppData\Roaming\Mesh Dynamics\logs`

**Location for config.json:**

**Mac:** `~/Library/Application Support/Mesh Dynamics/config.json`

[It may exists at `/Users/{​​​​​{​​​​​​​​​​​​user}​​​​​​​​​​​​}​​​​​​​​​​​​/Library/Application Support/Mesh Dynamics/config.json`] 
