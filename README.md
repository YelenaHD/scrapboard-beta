<img src="assets/scrapboard.png" width="72" alt="Scrapboard logo">

# Scrapboard

Scrapboard is a local-first whiteboard for Windows, with an iPhone and iPad preview. Arrange notes, checklists, images, links and sketches offline. Cloud sync is optional.

- [Windows x64 · Beta 12](https://github.com/YelenaHD/scrapboard-beta/releases/download/v1.0.0-beta.12/scrapboard-1.0.0-beta.12-windows-x64.zip)
- [iPhone and iPad · Preview 0.2.0](https://github.com/YelenaHD/scrapboard-beta/releases/download/v1.0.0-beta.12/Scrapboard.ipa)
- [Release notes](https://github.com/YelenaHD/scrapboard-beta/releases/tag/v1.0.0-beta.12)

## What's new in Beta 12

- **Scrapboard Cloud.** Back up both devices before syncing. Windows syncs automatically when enabled. On iOS, use **Cloud → Sync now**. All boards sync together without end-to-end encryption. If versions conflict, choose one complete workspace.
- **Cloud AI access.** Sync on iOS and grant access per board under **Cloud**. Trusted MCP clients connected through Windows with **Stay signed in** and **Cloud Sync** enabled can read granted boards and edit notes and links. Access is off by default.
- **Compact groups on Windows.** Automatic layout uses the space needed by text cards and preserves image proportions.
- **iOS preview.** Re-sign the IPA for sideloading on iOS or iPadOS 16 or later. Drag cards by their title bar and pinch to zoom. Some desktop features are still Windows-only.

## Windows features

- **Groups.** Use **+ Group** to organize cards. Double-click the title to rename, drag to move, and use the arrow to collapse or expand. The **...** menu offers automatic layout, free placement and one-time arrangement.
- **Click to place.** Click the canvas or a group before adding or pasting a card. PNG exports show the visible layout, while editable board files include collapsed cards too.
- **Animated GIFs.** Add a GIF as an image and click **Play GIF**. Playback stops when the GIF leaves the visible canvas. Choose **Efficient** or **Original resolution** under **Settings → GIF playback**, or turn animation off.
- **Board sharing.** Export an editable .scrapboard file or a PNG with the Scrapboard logo and project address. Use **Import** next to **+ New** to open shared boards as copies.
- **Settings.** Cloud Sync, Mobile, and the canvas background pattern are in one menu.
- **Desktop canvas.** Compact frameless link cards and ruled frameless notes, plus frameless images, a built-in calculator, and freehand drawing. Press **Ctrl+V** on the canvas to paste text, a web link, or an image as a card.
- **English and German.** Choose **EN** or **DE** in the sidebar. Use **Alt+Shift+S** to bring Scrapboard forward or minimize it while it runs.
- **Local AI access.** Enable **AI Access** on individual boards. Register the executable with a trusted Model Context Protocol (MCP) client as a stdio server with the argument `--mcp`, equivalent to running `scrapboard.exe --mcp`. The client can read supported board contents and edit notes and links on enabled boards. The server communicates through standard input and output.
- **Mobile LAN companion.** Open **Settings → Mobile** in the desktop toolbar to turn on access, scan the QR code on a phone or tablet on the same Wi-Fi, and enter the six-digit PIN. Read boards, check off items, and capture notes, links, and photos. Mobile access starts off. It uses unencrypted HTTP, so use it on a trusted network.
- **Local storage.** GIFs keep their original files. Other images are saved as compressed PNGs. Identical images share one file. Back up boards and images as a ZIP from the **Backup** menu.

## Windows quick start

1. Download `scrapboard-1.0.0-beta.12-windows-x64.zip` from the release's **Assets** and extract it.
2. Run `scrapboard.exe`. The portable beta requires no installer or account.
3. Explore the sample board or create your own. The ZIP includes the user guide and icons.

The beta executable is unsigned, so Windows SmartScreen may show a warning.

[Third-party licenses](THIRD-PARTY-LICENSES.txt)
