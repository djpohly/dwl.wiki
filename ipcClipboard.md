### Description
Adds functionality for clipboard. Requires the [ipc](https://github.com/djpohly/dwl/wiki/ipc) patch for dwl. By default requires [clipman](https://github.com/yory8/clipman) for the clipboard and [dwl-state](https://github.com/MadcowOG/dwl-state) for getting the appid of the focused application. You may add or remove applications to exclude from recording by adding or removing from the `excludes` array in `dwl-cliboard-watcher`.

Make sure that `wl-paste -t text -w dwl-clipboard-watcher` is running with dwl. **Note: `wl-paste` must start after dwl.**

### Downloads
 - [2023-3-01](https://github.com/djpohly/dwl/compare/main...MadcowOG:ipc-clipboard.patch)

### Authors
 - [MadcowOG](https://github.com/MadcowOG)