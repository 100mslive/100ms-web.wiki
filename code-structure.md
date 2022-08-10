### ⚠️ under construction

# Table of Contents
* [Directory Structure](#directory-structure)


This section explains the project structure and discusses a bit about how we have organized the code of the 100ms-web app.

## Directory Structure

```bash
.
├── common
├── components
│   ├── AppData
│   ├── Chat
│   ├── Connection
│   ├── Footer
│   ├── Header
│   ├── Hooks
│   ├── Input
│   ├── MoreSettings
│   ├── Notifications
│   ├── PIP
│   ├── Playlist
│   ├── Preview
│   ├── Settings
│   ├── Streaming
│   ├── Toast
│   ├── hooks
│   └── init
├── controllers
│   └── hls
├── images
├── layouts
├── plugins
│   ├── VirtualBackground
│   ├── transcription
│   └── whiteboard
├── primitives
└── services
```

## Details

### Common
 Contains some commonly used util functions, hooks and list all the constants used by the application.

### Components
 The heart of the application. Contains every component used in the app. A brief information on each of them is given below
* #### `AppData` - This folder contains some hooks and helper functions that uses 100ms SDK's [Store AppData](https://www.100ms.live/docs/javascript/v2/features/store-appdata). You can use them or build over this for your custom needs.

* #### `Chat` - The chat component you see on the right side of your screen in the 100ms web app.
* #### `Connection` - The tiny connection symbol on the top right of the videoTile. Lets you visualize the peer's connection.
* #### `Footer` - The footer component. Contains two different footers for Conference and Streaming.
* #### `Header` - The header component. Everything you see on the top of the page. (e.g) Participant list, Streaming Actions etc.
* #### `Hooks`  - Some helper hooks.
* #### `Input` - This contains a small `KeyboardInputManager` which handles the shortcuts. Currently it has audio/video toggles and could be expanded to suit you needs. Use this Manager if you want to include more shortcuts.
* #### MoreSettings
│   ├── Notifications
│   ├── PIP
│   ├── Playlist
│   ├── Preview
│   ├── Settings
│   ├── Streaming
│   ├── Toast
│   ├── hooks
│   └── init