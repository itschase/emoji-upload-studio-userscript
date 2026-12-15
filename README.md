# Emote Forge Upload Studio Bridge

[![Use: Install the browser bridge](https://img.shields.io/badge/Use-Install%20the%20browser%20bridge-315CA8?style=for-the-badge&labelColor=24283B)](https://greasyfork.org/en/scripts/605370-emoji-gg-upload-studio-worker)
[![Install: Greasy Fork](https://img.shields.io/badge/Install-Greasy%20Fork-315CA8?style=for-the-badge&labelColor=24283B)](https://greasyfork.org/en/scripts/605370-emoji-gg-upload-studio-worker)
[![kofi: buy me a coffee](https://img.shields.io/badge/kofi-buy%20me%20a%20coffee-blue?style=for-the-badge)](https://ko-fi.com/itschase)
![Component: Version-matched bridge](https://img.shields.io/badge/Component-Version--matched%20bridge-176B70?style=for-the-badge&labelColor=24283B)
[![License: MIT](https://img.shields.io/badge/License-MIT-49566D?style=for-the-badge&labelColor=24283B)](LICENSE)

Public distribution mirror for the Tampermonkey userscript used by [Emote Forge Upload Studio](https://emote-forge.itschase.workers.dev/).

The userscript and Upload Studio are separate components. Their release versions must match for uploads to run. Install or update through [Greasy Fork](https://greasyfork.org/en/scripts/605370-emoji-gg-upload-studio-worker) or use the update action inside Upload Studio.

This repository intentionally contains only the browser userscript and its license. The Upload Studio application and backend are maintained separately.

## Get the bridge working

1. Install Tampermonkey in the browser profile you will use with Emoji.gg.
2. Open [Upload Studio](https://emote-forge.itschase.workers.dev/) and use its install or update action, or install through [Greasy Fork](https://greasyfork.org/en/scripts/605370-emoji-gg-upload-studio-worker). Enable one current copy of the script.
3. Reload Studio and close stale upload tabs before opening a fresh run. Verify Studio recognizes the bridge, then sign in to the intended Emoji.gg account.
4. Start with a small batch. Check the outcome in Studio and the destination account before retrying anything marked uncertain.

| Status | What to check |
| :--- | :--- |
| **Bridge not detected** | Tampermonkey is enabled for the Studio and Emoji.gg in this profile; refresh after installation. |
| **Version mismatch** | Update from Studio using the same browser profile. Check the installed userscript version rather than the GitHub repository's last commit date. |
| **Tabs do not open** | Allow popups for the Studio site and start the run from its button. |
| **Submitted vs. uncertain** | Confirm the result on the destination account if Studio could not verify it. Do not blindly resubmit. |

> [!NOTE]
> This repo distributes the browser bridge, not the Studio. For Discord access, the import/metadata workflow, and queue recovery, see the [Upload Studio README](https://github.com/itschase/emoji-upload-studio#readme).
