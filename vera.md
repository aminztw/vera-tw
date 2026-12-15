# Véra

**Language：** [繁體中文（台灣）](./README.md) | [简体中文](./README.zh-CN.md) | **English**

> We’re not searching for anything except people. We don’t need other worlds. We need mirrors.  
> - Stanisław Lem

Véra is a jailbreak released on 10/08/26 by [Ava](https://ko-fi.com/yubaix) and [sparklerfish](https://ko-fi.com/sparklerfish).

> [!IMPORTANT]
> Local Markdown mirror of [Kindle Modding Wiki — Véra](https://kindlemodding.org/jailbreaking/Vera/) ([KindleModding/kindlemodding.github.io](https://github.com/KindleModding/kindlemodding.github.io)).
> - **Fetched on**: 2026-12-16 (please refer to the [official page](https://kindlemodding.org/jailbreaking/Vera/) for the latest updates)
> - **Modifications**: Converted HTML page to Markdown with images saved locally in `./images/`. Traditional Chinese (Taiwan) translation is available in [README.md](./README.md).
> - **License**: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (Non-Commercial use only). See [LICENSE](./LICENSE).

## Prerequisites

- A Kindle
- A supported model and firmware, as you have been led here by the **[Jailbreaking Wizard](https://kindlemodding.org/jailbreak-wizard.html)**.
- You have read [this overview](https://kindlemodding.org/jailbreaking/) and [filled the device](https://kindlemodding.org/jailbreaking/prevent-auto-update/), if applicable
- A Wi-Fi connection.

> [!NOTE]
> If you face any difficulty in following these guides, please navigate to the [troubleshooting](#troubleshooting) section, and/or make a ticket in the KindleModding Discord support forums/Community Reddit.

## Installation Guide

If you would like, you may also follow a [video form of this guide](https://youtu.be/2Q2YrYeWJ-s).

### Step 1: Before Jailbreaking...

> [!CAUTION]
> **Warning!**
>
> Jailbreaking often involves connecting to the Internet.
> Before beginning **any** jailbreaking process, please remember to [fill up your Kindle](https://kindlemodding.org/jailbreaking/prevent-auto-update/) as to avoid ruining the jailbreak mid-process. Additionally, please ensure **you have read [this](https://kindlemodding.org/jailbreaking/)** before you start.

If you have done the above, please commence to the next step.

### Step 2: Note your device's firmware version

On your Kindle, open the device info menu. (`3 Dots → Settings → Device options → Device info`)

Note down your exact firmware version for later. The specific value should be the one after "Kindle" with multiple numbers and dots between each number.

> [!NOTE]
> The specific value should be the one after "Kindle" with multiple numbers and dots between each number.

![Firmware version](./images/firmware.png)

Exit out of the menu by clicking the X in the top right.

### Step 3: Navigate to your Kindle's browser.

On your Kindle, open the **Web Browser** (`3 Dots → Web Browser`)

Then, navigate to the following URL:

`https://kindlemodding.org/vera`

![Kindle Web Browser](./images/browser.png)

### Step 4: Select Model + Enter Firmware

Once you are on the website, choose your device from the selectable options if prompted.

Then, select your firmware from the dropdown box.

> [!NOTE]
> If your firmware does not appear in the dropdown box, but is above 5.17 and below 5.19.6, it is recommended to try the nearest firmware listed below/above your current firmware. This is not guaranteed to work, and it is recommended to join the discord server for support if this occurs.

![Select Model and Firmware](./images/firmwareselect.png)

### Step 5: Download Both Books + Exit Browser

> [!WARNING]
> Wait 2-3 seconds after closing your browser in order to ensure that you click the correct book on the next step.

If the previous step was done correctly, two download links will appear.

Click the Font Calibration book link and click "Ok" to confirm the download.

Click your device-specific Véra book link and click "Ok" to confirm the download.

![Download confirmation](./images/downloadconfirm.png)

After downloading, quit the browser by hitting the X in the upper right corner of the browser.

> [!WARNING]
> Do **not** disable Wi-Fi at this point. It is required until the final step of the jailbreak is completed.

### Step 6: Enter "Aa" Menu

After closing the browser, click the "Font Calibration" book in your library.

Tap the top of the screen. An overlay should appear. In this overlay, click "Aa".

![Aa menu overlay](./images/overlay.png)

### Step 7: Modify font values

Select the "Font" menu at the bottom.

Set the "Font Family" to Bookerly. Set "Bold" to 0. Set "Size" to the maximum possible value.

Your screen should match the image below after making these changes.

![Font values](./images/fvalues.png)

### Step 8: Modify line spacing value

Select the "Layout" menu at the top, or the "Spacing" option if it appears.

If you clicked the "Layout" menu at the top, select the medium option for "Spacing" (left image).

If you clicked the "Spacing" option at the bottom, set "Line Spacing" to 2 (right image), then tap the arrow in the top left of the spacing menu.

![Line spacing settings](./images/split.png)

### Step 9: Creating a theme

Select the "Themes" menu at the top, or the "Spacing" option if it appears.

Click "Save current settings" and then click "Save" again to save as a theme.

Then, exit out of the book by tapping the top left corner of the screen 3 times ("Home" or "Library" button).

![Creating a theme](./images/split2.png)

### Step 10: Jailbreak!

After closing the book, click the "Véra" book in your library.

After a few seconds, some text should flow from the top left of your screen, and a "RESTARTING GUI" screen should pop up.

After the GUI has restarted, the books downloaded earlier can be deleted (Véra and Font Calibration).

> [!NOTE]
> You can safely ignore any "application error" popups, they are irrelevant.

> [!NOTE]
> If you get stuck on any sort of screen during or after this point, it is safe to hold down the power button and reboot.

![Restarting GUI](./images/restarting.png)

### Step 11: After Jailbreaking...

> [!TIP]
> **What's Next?**
>
> Commence to the [What's Next](https://kindlemodding.org/jailbreaking/whats-next/) section to read about installing scriptlets, homebrew, and KOReader.
> Read the **whole section** thoroughly.

> [!CAUTION]
> You may now **delete** any filler files. Updates have been automatically blocked for you.
>
> Before you do this, also **remove any existing update files with a `.bin` extension**, if they exist in the Kindle's root.

Have fun! :)

## Troubleshooting

### Common Issues

- Nothing happens after first opening the book
  - Ensure that steps 6-9 were followed exactly. If it still doesn’t work, join the discord server for support.
- When I open either book, the error “If you have bought this item from amazon, delete it and download again with the cloud.” appears.
  - Delete both books, reboot your Kindle, and try again. If it still doesn’t work, join the discord server for support.

## Special Thanks To

- Perplexity for a lot of tooling advice while creating this jailbreak, as well as motivating me to start creating one.
- [sparklerfish](https://give.thetrevorproject.org/give/63307#!/donation/checkout) for creating the website used in the jailbreak, as well as collaborating with me on finding the initial exploit.
- [scam.net](https://ko-fi.com/scamdotnet1) for coming up with the initial idea for the website.
- Lastcandy for being an exemplary beta tester who helped find a bug that would have gone otherwise unnoticed—accelerating the release date significantly.
- All beta testers: MEFJU, scriptologist, .the.mail.man, chiikawacheeks, leemonoid, kaspar, mefju, lastcandy, init0, jyutgeisi
