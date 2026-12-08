<div align="center">

# 🦊 OTA Hub

**The update feed for [Fox Relay](https://github.com/fox-relay) ROM builds**

![Device](https://img.shields.io/badge/device-Redmi%209A%20(blossom)-ff7a18?style=for-the-badge)
![ROM](https://img.shields.io/badge/ROM-PixelOS%2014-6c47ff?style=for-the-badge)
![Feed](https://img.shields.io/badge/feed-JSON-2ea44f?style=for-the-badge)

*Your phone reads one small JSON file. Edit it, and the update shows up in Settings.*

</div>

---

## ✨ How it works

```
 you publish a build          you edit one JSON file           the phone checks the feed
 (GitHub Release zip)   ──►   pixelos/fourteen/blossom.json ──►  Settings ▸ Updates ▸ shows it
```

Builds with the Updater app (`IS_OFFICIAL=true`) fetch:

```
https://raw.githubusercontent.com/fox-relay/ota-hub/main/pixelos/<version>/<device>.json
```

| Part | Value today | Comes from |
| --- | --- | --- |
| `<version>` | `fourteen` | `net.pixelos.version` on the phone |
| `<device>` | `blossom` | `ro.custom.device` on the phone |

> The repository **must stay public** and the branch must stay **`main`**: the phone downloads the file anonymously.

## 📁 Layout

```
pixelos/
└── fourteen/
    └── blossom.json     ← the one file you edit for each new build
```

Other ROMs or Android versions get their own folder later (for example `pixelos/fifteen/…`).

## 🚀 Publish an update

1. Build the ROM and upload the zip to a GitHub Release (a direct download link is needed).
2. Fill in the values below in `pixelos/fourteen/blossom.json`. **It is the same file every time: replace the old values, don't create a new file.**
3. Commit to `main`. The phone sees the new build the next time it checks.

### Entry format

```json
{
  "datetime": 1796630760,
  "filename": "PixelOS_blossom-14.0-20261207-0806.zip",
  "id": "pixelos-blossom-20261207-0806",
  "size": 1750000000,
  "url": "https://github.com/OWNER/REPO/releases/download/TAG/PixelOS_blossom-14.0-20261207-0806.zip",
  "version": "fourteen",
  "filehash": "d7dfea0043e905304d82eb8e781a03a2",
  "maintainers": [{ "name": "fiyuu", "github_username": "kitsunee02" }]
}
```

> ⚠️ This is only an example. Don't commit it as it is: use the real values of the build you are publishing.

| Field | What to put | How to get it |
| --- | --- | --- |
| `datetime` | Build time, UTC, as a Unix number | `date -u -d "2026-12-07 08:06" +%s` (the time is in the zip name) |
| `filename` | Exact zip name | The zip you uploaded |
| `id` | Any unique text | The zip name without `.zip` works well |
| `size` | Zip size in **bytes** | `stat -c %s file.zip` |
| `url` | Direct download link | The GitHub Release asset link |
| `version` | Always `fourteen` for this folder | Leave it |
| `filehash` | **MD5** of the zip (not SHA-256) | `md5sum file.zip` |
| `maintainers` | Name and GitHub username | Leave it |

Optional fields: `donate_url`, `forum_url`, `website_url`, `news_url`, and `ota_datetime` (the oldest build that may update directly; older ones need a clean flash).

### Quick helper

```bash
Z=PixelOS_blossom-14.0-20261207-0806.zip
echo "datetime: $(date -u -d "2026-12-07 08:06" +%s)"
echo "size:     $(stat -c %s "$Z")"
echo "filehash: $(md5sum "$Z" | cut -d' ' -f1)"
```

## ❓ FAQ

**The update doesn't show up.**
The phone only offers a build whose `datetime` is **newer** than the installed one. Check it against `getprop ro.system.build.date.utc` on the phone, and open the raw feed URL in a browser to confirm the JSON loads.

**Do I keep old builds in the file?**
No. The feed holds a single entry: the newest build.

**The first install?**
Builds made before the Updater existed can't update themselves: flash the first Updater-enabled build manually once.

---

<div align="center">

Made with 🦊 by [fiyuu](https://github.com/kitsunee02) · part of [Fox Relay](https://github.com/fox-relay)

</div>
