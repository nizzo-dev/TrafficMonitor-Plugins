# Changelog

All notable changes to this plugin collection are documented here.

## v1.0.0 - 2026-07-24

- First public release of the TrafficMonitor plugin collection.
- Added network, peripheral-status, and system-UI plugin categories.
- Added Chinese installation, download, plugin-reference, and update documentation.

## v1.0.1 - 2026-07-24

- Reorganized the repository so every plugin has its own directory and README.
- Changed releases from one combined archive to individual plugin ZIP files.

## v1.0.2 - 2026-07-24

- Expanded the functional description and intended-device information for every plugin.

## v1.0.3 - 2026-08-03

- Added live proxy-only upload and download rates to ClashVergeTrafficPlugin.
- Added direct Clash Verge `verge-mihomo` named-pipe support without requiring the TCP external controller.

## v1.0.4 - 2026-10-14

- ClashVergeTrafficPlugin: discover Clash Verge 2.5.4 `verge-mihomo-production-<hash>` pipes when the legacy pipe is unavailable; fall back to TCP only when the controller is listening.
- ClashVergeTrafficPlugin: yellow/red speed badges above 512 KB/s and 1 MB/s.
- CursorUsagePlugin: show total tokens used in the current billing cycle on hover and in plugin options.

## v1.0.5 - 2026-12-04

- TransparentTaskbarPlugin: replace 500ms polling with event-driven `SetWinEventHook` window-state monitoring and single-pass maximized-window tracking to eliminate maximize/restore transparency lag.
- TransparentTaskbarPlugin (`TaskbarAccentHook.dll`): add direct fast-path sync apply and shared sequence-number change detection to remove redundant Explorer hook work.

## v1.0.6 - 2026-12-29

- ClashVergeTrafficPlugin (v1.4.6): add legacy GDI `DrawItem()` fallback for TrafficMonitor builds older than plugin API v8.
- ClashVergeTrafficPlugin: fix cross-machine VPN rate reading (support `"connections":null`, strict top-level YAML/JSON parsing, IPv6 loopback fallback, portable Clash Verge directories, `ERROR_PIPE_BUSY` retry, flexible HTTP response parsing, candidate/empty secret fallback, and VPN error diagnostics in tooltip).
- ClashVergeTrafficPlugin: read custom label text from TrafficMonitor's `config.ini` (`[plugin_display_str_taskbar_window]` / `[plugin_display_str_main_window]`) so display-text customization works on official TrafficMonitor builds without `EI_LABEL_TEXT`, with `EI_LABEL_TEXT` priority and per-item cleanup.
- ClashVergeTrafficPlugin: measure percentage and label widths from the active font/DPI instead of a hardcoded `48` px value so the usage percentage is no longer truncated as `68...` on high-DPI displays.
