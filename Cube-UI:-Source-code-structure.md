There are Web version as well Devtool (installable) version available. Both versions shares source code with each other. There are some unique features, which are available only in *Devtool* due to constraints in browsers.

## Folder structure

`cubeui/src` contains UI development code. Following folders are present under `src`:

* `common` : Contains common UI components, Pages in react. Web UI as well Devtool is built using `common/pages`.
* `electron` : Contains Electron core files running as NodeJS service in Devtool. 
* `pages/settings` : Settings page for Electron. Appears in menu.
* `shared` : Contains files/data which are used by `electron` core as well as web UI.
* `styles` : Common CSS styles, bootstrap files are part of this folder.
* `templates` : HTML files to server different pages.


