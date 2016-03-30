## [tool-bar-main](https://atom.io/packages/tool-bar-main)

**Normal**

![image](https://cloud.githubusercontent.com/assets/6136383/14066642/1ba8bde0-f48a-11e5-96e8-946ccd03513a.png)

**dev mode**

![image](https://cloud.githubusercontent.com/assets/6136383/14066653/3266a95c-f48a-11e5-8281-4a7c5d72f8a7.png)

`toolbar.json5`
```json5
[
  {
    "type": "button",
    "icon": "document",
    "callback": "application:new-file",
    "tooltip": "New File",
    "iconset": "ion"
  },
  {
    "type": "button",
    "icon": "folder",
    "callback": "application:open-file",
    "tooltip": "Open...",
    "iconset": "ion"
  },
  {
    "type": "button",
    "icon": "archive",
    "callback": "core:save",
    "tooltip": "Save",
    "iconset": "ion"
  },
  {
    "type": "spacer"
  },
  {
    "type": "button",
    "icon": "search",
    "callback": "find-and-replace:show",
    "tooltip": "Find in Buffer",
    "iconset": "ion"
  },
  {
    "type": "button",
    "icon": "shuffle",
    "callback": "find-and-replace:show-replace",
    "tooltip": "Replace in Buffer",
    "iconset": "ion"
  },
  {
    "type": "spacer"
  },
  {
    "type": "button",
    "icon": "navicon-round",
    "callback": "command-palette:toggle",
    "tooltip": "Toggle Command Palette",
    "iconset": "ion"
  },
  {
    "type": "button",
    "icon": "gear-a",
    "callback": "settings-view:open",
    "tooltip": "Open Settings View",
    "iconset": "ion"
  },
  {
    "type": "spacer",
    "mode": "dev"
  },
  {
    "type": "button",
    "icon": "refresh",
    "callback": "window:reload",
    "tooltip": "Reload window",
    "iconset": "ion",
    "mode": "dev"
  },
  // Run script is not supported yet.
  {
    "type": "button",
    "icon": "terminal",
    "callback": "",
    "tooltip": "Toggle Developer Tools",
    "mode": "dev"
  }
]

```