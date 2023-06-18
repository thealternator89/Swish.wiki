There are two ways to configure how Swish works; Environment variables and your `.swishrc` file

- If a property is present in the `.swishrc` file, it will take precedent
- The environment variables are used if the _specific_ configuration isn't set in the `.swishrc`

## Environment Variables

Set environment variables before launching Swish (or set as permanent environment variables) to use these.

## .swishrc

Create a file named `.swishrc` in your home directory:
- **`~/.swishrc`** on Mac/Linux
- **`%USERPROFILE%\.swishrc`** on Windows.

`.swishrc` is a JSON file, below is an example:

```json
{
  "userPlugins": "~/Code/Swish-Plugins",
}
```

# Available Config

## Global

| Config Key | Environment Variable | Description |
| ---------- | -------------------- | ----------- |
| `userPlugins` | `SWISH_PLUGIN_PATH` | The path to the directory containing your user plugins.<br>Note that `~` can be used on Windows as well as Linux and Mac. On Windows it refers to `%USERPROFILE%` |

## Core

_No specific config_

## Clip

| Config Key | Environment Variable | Description |
| ---------- | -------------------- | ----------- |
| `clip.hotkey` | `SWISH_CLIP_HOTKEY` | The hotkey to use to trigger Swish Clip - must be a valid Electron [Keyboard Accelerator](https://www.electronjs.org/docs/latest/api/accelerator) |
| `clip.iconMode` | N/A | Override the default color scheme for the tray icon - either `dark` or `light` |

## Desktop

_No specific config_

## GUI _(Deprecated)_

| Config Key | Environment Variable | Description |
| ---------- | -------------------- | ----------- |
| `editor.font` | N/A | Font to use for the editor |
| `editor.ligatures` | N/A | Whether to use ligatures in the editor (only if the specified font supports them) |

## Web

| Config Key | Environment Variable | Description |
| ---------- | -------------------- | ----------- |
| `web.port` | `SWISH_WEB_PORT` or `PORT`  | The port that the webserver should bind to |

_Both `SWISH_WEB_PORT` and `PORT` set the `web.port` config. `SWISH_WEB_PORT` takes precedence._