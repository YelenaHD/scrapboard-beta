<img src="assets/scrapboard.png" width="72" alt="Scrapboard logo">

# Scrapboard

Scrapboard is a local-first whiteboard for Windows, iPhone and iPad. Arrange notes, checklists, images, links and sketches offline. Cloud sync is optional.

- [Windows x64 · 1.0.2](https://github.com/YelenaHD/scrapboard-beta/releases/download/v1.0.2/scrapboard-1.0.2-windows-x64.zip)
- [iPhone and iPad · 1.0.1](https://github.com/YelenaHD/scrapboard-beta/releases/download/v1.0.1/Scrapboard.ipa)
- [Release notes](https://github.com/YelenaHD/scrapboard-beta/releases/tag/v1.0.2)

## Scrapboard 1.0.2 for Windows

- Images load in the background so you can keep moving around the board while they open.
- Visible images load first. Scrapboard then preloads up to eight nearby images within the existing 16-image offscreen cache.
- Returning to a recently viewed area reuses cached previews. Image quality is unchanged.

## Cloud sync and updates

- **Windows** now lets you grant or revoke cloud AI access for the current board under **Settings → Cloud Sync** after syncing. The sidebar switch controls local access separately. Connected agents can read shared boards and edit notes and links.
- **Windows** checks GitHub for stable updates at startup. Downloads and installation remain manual.
- **Windows and iOS** now support optional **Password unlock**. Enable it once on a synced, unlocked device to use your email and password on other devices. This stores an encrypted copy of your key online. The sign-in provider could access it using your password. Keep the recovery code offline even if you enable this option.

Already using encrypted sync? Keep your existing key. After a password reset, use an unlocked device or your recovery code to renew password unlock. If upgrading from Beta 12, back up and sync all devices before migrating on Windows.

Extract the Windows x64 ZIP or re-sign the IPA for iOS or iPadOS 16 or later.

### Set up encrypted sync

1. **Upgrading from Beta 12?** Back up every device and finish syncing with the old apps first. Close them once Windows has your latest boards. After migration, use version 1.0.0 or later on every device.
2. On one Windows PC, sign in under **Settings → Cloud Sync**. Create a recovery code, save it offline and re-enter it. Windows checks the existing cloud snapshot and creates a local ZIP with linked media before migration. Wait for **Up to date**.
3. On other devices, sign in with the same account and enter the saved code if prompted. On iOS, use **Cloud → Sync now**. Windows syncs automatically when enabled. A conflict requires choosing one complete workspace.
4. Cloud AI access resets during migration. To share a board again, sync and open **Settings → Cloud Sync → Cloud AI access** on Windows or **Cloud → AI access** on iOS for that board. Trusted MCP clients connected through a signed-in Windows PC with **Stay signed in** and sync enabled can read shared boards and edit notes and links.

**Keep the recovery code private.** Resetting your password cannot restore the key. Local files, exports and folder sync are outside cloud encryption. Earlier media and historical backups may still contain readable data. The service can see account identifiers, revisions, object counts, transfer times and approximate sizes.

### iPhone and iPad

Re-sign the IPA for sideloading on iOS or iPadOS 16 or later. Drag cards by the title bar and pinch to zoom. Initial cloud encryption setup requires Windows. Some desktop features are Windows-only.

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

1. Download `scrapboard-1.0.2-windows-x64.zip` from the release's **Assets** and extract it.
2. Run `scrapboard.exe`. The portable app requires no installer or account.
3. Explore the sample board or create your own. The ZIP includes the user guide and icons.

The executable is unsigned, so Windows SmartScreen may show a warning.

[Third-party licenses](THIRD-PARTY-LICENSES.txt)
