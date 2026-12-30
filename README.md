# Entire Client

**Entire** is a desktop client for **Gota.io** with a revamped dark UI, multi-client support, combat tools and full customization.

Buy a license and get support in our Discord: **[discord.gg/GeWMjtb3r](https://discord.gg/GeWMjtb3r)**

---

## Download

Latest releases: **[GitHub Releases](https://github.com/dommilife80-crypto/Entire-gota-Client/releases/latest)**

Official sources only:

- GitHub Releases (this repository)
- Discord server: **[discord.gg/GeWMjtb3r](https://discord.gg/GeWMjtb3r)**

Do not download Entire from third-party mirrors, reposts or other servers. If someone sends you a modified build, it is not official.

---

## Features

- **Revamped UI** — clean dark interface with full theme customization
- **Multi-Client** — run two clients at the same time with separate status and control
- **FastFeed** — automated feeding with target tracking and aim hold
- **Multi FastFeed** — trigger FastFeed on the inactive client from the active one
- **Auto Reverse** — automatic reverse split with configurable split count (1x–8x)
- **Anti-Bait** — counter-split protection against enemy bait splits
- **Rev Auto-Aim** — predictive auto-aim for reverse splits with target leading
- **Solotrick** — automatic and manual Solotrick mode
- **Line Split** — linesplit automation with configurable modes
- **Diagonal Lines** — diagonal line overlay with auto-align and lock (45°, 63°, 26°)
- **Split Macros** — quick split macros for multi-split combos
- **Local Cell Panel** — custom skin, name font, name colors, effects and cell options
- **Local Chat Titles** — choose any Gota chat title and use it locally in chat
- **Motion Blur** — visual motion blur effect
- **Custom Keybinds** — rebind nearly every client feature and macro

---

## System Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **Internet connection**
- **Discord account** (for license purchase and support)

---

## Installation

1. Open **[GitHub Releases](https://github.com/dommilife80-crypto/Entire-gota-Client/releases/latest)** and download the latest `Entire Setup x.x.x.exe`.
2. Run the installer.
3. If Windows SmartScreen appears, click **More info** → **Run anyway**.
4. Launch **Entire**.
5. On the license screen paste your key in the format `ETR-XXXX-XXXX-XXXX-XXXX` and click **Activate Key**.
6. Wait for verification — the client will open automatically.

After launching the client, select a Gota.io server, connect and configure your features in the right-side panel (**Cell Panel**, **Chat Titles**, **Themes**, **Keybinds**, **Options**).

---

## How to Buy

Entire requires a paid license key.

1. Join the Discord server: **[discord.gg/GeWMjtb3r](https://discord.gg/GeWMjtb3r)**
2. Check plans and prices in the store channels.
3. Read the purchase guide and open a **support ticket** to place an order.
4. After payment you receive:
   - a license key (`ETR-XXXX-XXXX-XXXX-XXXX`)
   - the **Buyer** role, which unlocks the releases category
5. Download the latest build from the releases channel and follow the setup guide.

**Important:**

- Purchase only through a ticket in the Discord server. Staff will never DM you first asking for payment.
- Never share your license key with anyone.
- One license key works on one device (HWID).

---

## Updating

When a new version is released:

1. Check **GitHub Releases** or the Discord releases channel.
2. Download the new installer.
3. Install it over the old version — your settings and license are kept.

If the client shows **Update Required**, your build is outdated: download the latest release.

---

## Troubleshooting

**The client says "Invalid license key"**
Check the format: `ETR-XXXX-XXXX-XXXX-XXXX`. Copy the key directly and make sure there are no extra spaces.

**The client says "Update required"**
Download the latest build from GitHub Releases or Discord.

**Moving Entire to another PC / HWID changed**
Open a support ticket in Discord with your license key and the new HWID (shown on the license screen).

**The client does not start or is flagged by antivirus**
Add the client folder to your antivirus exclusions if it was quarantined, then install the latest release.

**The client shows "Device Permanently Banned"**
Open a ticket in Discord to appeal.

---

## FAQ

**Is Entire free?**
No. Entire requires a paid license key.

**Can I use one key on multiple PCs?**
No. One key = one device (HWID). Contact support if you need to move to another PC.

**Will I get banned in Gota.io?**
No software can guarantee immunity from game moderation. Use Entire at your own risk.

**Where can I get help?**
In the Discord server: **[discord.gg/GeWMjtb3r](https://discord.gg/GeWMjtb3r)** — open a ticket in the support channel.

---

## Security

- Staff will never ask for your Discord password or token.
- Do not share your license key, HWID or account credentials publicly.
- Only use builds downloaded from this repository's Releases or the official Discord server.

---

## Development

Requirements: Node.js, npm and Visual Studio Build Tools (C++ workload) for the native module.

```powershell
npm install
npm run build:native
npm start
```

Build the Windows installer:

```powershell
npm run build
```

The installer is written to `dist/`. Build unpacked app only:

```powershell
npm run pack
```

### Project structure

```text
src/                  Client UI, renderer logic and combat core (JS)
src/features/         Combat core (JS fallback + Electron bridge)
native/               Native combat engine (C++ / Node-API)
scripts/              Build scripts, Discord setup and bot scripts
main.js               Electron main process
preload.js            Electron preload bridge
```

---

## Disclaimer

Entire is a third-party client and is not affiliated with, endorsed by or associated with Gota.io or Discord. Use the client at your own risk.

---

## Links

- **Discord:** https://discord.gg/GeWMjtb3r
- **Releases:** https://github.com/dommilife80-crypto/Entire-gota-Client/releases
- **Owner:** @weyyn
