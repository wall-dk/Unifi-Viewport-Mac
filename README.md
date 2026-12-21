<p align="center"><img src="docs/icon.png" width="160" alt="JW Viewport icon"></p>

# JW Viewport

Turns a Mac into a **viewer for UniFi Protect**: Protect adopts it like a ViewPort, you pick a
Multi-View for it in Protect, and the Mac shows those cameras full screen – no login on the Mac.

> **Unofficial community project; not affiliated with or endorsed by Ubiquiti Inc.**
> No Ubiquiti firmware, code, logos or images are included.
> "UniFi", "UniFi Protect" and "ViewPort" are trademarks of Ubiquiti Inc., used only to describe compatibility.

<p align="center"><img src="docs/social-preview.png" width="800" alt="JW Viewport – turn a Mac into a viewer for UniFi Protect"></p>

## Download
**[Download JW-Viewport-macOS.zip](../../raw/main/JW-Viewport-macOS.zip)**
(or from [Releases](../../releases/latest), under *Assets*).

Free to use – see [LICENSE](LICENSE). The source code is not public.

## Features
- **Adopted from Protect** under *UniFi Devices*, like a ViewPort – no username or password on the Mac.
- **Shows the Multi-View chosen in Protect**, including cameras without RTSPS. Hardware decoding.
- **Status screens**: setup, *Connecting…*, *Unable to Connect*, console updating/restarting, waiting for a Multi-View.
- **Camera states in each tile**: loading, disconnected, restarting, and firmware update progress.
- **Commands from Protect**: restart, locate (flashes the screen), firmware update, time zone.
- Connection speed and Wi-Fi signal are reported to Protect.
- Opens at login, goes full screen, keeps the display awake, reconnects by itself.
- Can run next to other UniFi emulators on the same Mac with its own IP address.

## Requirements
- A Mac with Apple Silicon (M1 or newer), macOS 13 or later.
- UniFi Protect on a UniFi console in the same network.

## Install
1. Download and unzip **JW-Viewport-macOS.zip**.
2. Drag **ViewPort Mac.app** to *Applications* and open it.
   The app is not notarized: the first time, right-click the app → **Open** → **Open**.
3. Allow *Local Network* access when macOS asks.
4. In UniFi Protect open **UniFi Devices**, find the new viewer and click **Adopt**.
5. Choose a Multi-View for it in Protect. Rename it there if you like.

To start over as a new device: remove it in Protect, quit the app and delete
`~/Library/Application Support/ViewPortMac/device/`.

### Running next to another emulator (port 8080)
Protect always adopts viewers on port **8080**. If another program on the Mac already uses that port,
double-click **Install own IP.command** from the zip and type a free IP address on your network
(or set *Own IP address* under ⌘, Settings). Run it with `remove` to undo.

## Shortcuts
| Key | Action |
|---|---|
| Double-click a camera | One camera in high quality / back to the grid |
| ⌘R | Restart cameras |
| ⌃⌘F | Full screen |
| ⌘I | Info and log |
| ⌘, | Settings |

## Privacy
Everything stays on your network. The app talks only to your UniFi console. Its device identity
is stored in `~/Library/Application Support/ViewPortMac/device/` and its log in
`~/Library/Logs/ViewPortMac/` – don't share those files publicly.

## Problems?
Open an [issue](../../issues). Attach a screenshot, but never the device folder or your log.
