# Hivecraft Hive Builder

Scan your Bee Swarm Simulator hive on Windows, then open it in the [Hivecraft Combo Planner](https://hive-combo-planner.talenteddecor3.chatgpt.site/) to check your bees and plan changes.

## Download v1.2.1

[Windows x64 EXE](https://github.com/Hiccup172/hivecraft-macro/releases/download/v1.2.1/Hivecraft-Hive-Builder.exe) · [ZIP with verification tools](https://github.com/Hiccup172/hivecraft-macro/releases/download/v1.2.1/Hivecraft-Hive-Builder-v1.2.1.zip) · [Release notes and SHA-256 hashes](https://github.com/Hiccup172/hivecraft-macro/releases/tag/v1.2.1)

Open **Hivecraft-Hive-Builder.exe**. If you downloaded the ZIP, extract it first. No Python installation is needed. The EXE is unsigned. Compare the download's SHA-256 with the release notes to verify file integrity.

## Quick start

**Quick scan** gives you the bee layout. **Advanced scan** adds levels, gifted status, mutations and Beequip details. Both scans give you **5 seconds** to switch back to Roblox. Press **F9** or **Esc** to stop.

### 1. Scan your hive

1. In Roblox, close open menus and fit your whole hive on screen. Keep all four corners visible.
2. In Hive Builder, set **Occupied slots** to your bee count. Click **Quick scan (no clicks)** and return to Roblox. Keep the camera still.
3. If a preview appears, adjust the corners until the dots sit over the bees. For each orange slot, compare the photo with the prediction. Click **Confirm** or **Deny / choose another**.

Once every bee is confirmed, you can run the advanced scan. If you only need the layout, skip to step 3.

### 2. Run the advanced scan (optional)

1. Keep the same Roblox window and camera angle. Click **Scan & inspect bee details** and return to Roblox. For a faster pass, tick **3× speed for detailed scan** before starting.
2. Let the macro move the mouse and open Beequip cards. If it pauses for help, close the menu it names, then click **Done**.
3. Review purple slots for possible Beequip limit conflicts and red slots for uncertain readings. Click a flagged slot in **Current Hive**. Compare **Hover tag** and **Beequip stats** with the detected values. Correct any mistakes, tick **Mark reviewed** and click **Save bee**.

### 3. Import the scan into the website

1. Click **Export Hive** beside **Current Hive**. The link is copied automatically. Screenshots stay on your computer.
2. Open the [Hivecraft Combo Planner](https://hive-combo-planner.talenteddecor3.chatgpt.site/) and click **Import hive**. Under **Starting hive**, choose **Paste link**, paste with **Ctrl+V**, then click **Import hive**.
3. Click a bee to see its stats or choose **Edit Bee** to change it. Click an empty slot to add a bee. To try changes while keeping your original layout, use **Copy Starting Hive** to create a goal and edit the **Goal hive**.

**Opened the export link directly?** Choose **Use shared hive as starting hive** to put the scan on the starting board.

Unofficial fan tool. Use only where automation is permitted.

## Roadmap

Track planned and completed features in GitHub Issues.

**[To do](https://github.com/Hiccup172/hivecraft-macro/issues?q=is%3Aissue%20is%3Aopen%20label%3Aroadmap%20-label%3A%22in%20progress%22)** · **[In progress](https://github.com/Hiccup172/hivecraft-macro/issues?q=is%3Aissue%20is%3Aopen%20label%3Aroadmap%20label%3A%22in%20progress%22)** · **[Done](https://github.com/Hiccup172/hivecraft-macro/issues?q=is%3Aissue%20is%3Aclosed%20reason%3Acompleted%20label%3Aroadmap)** · [All roadmap issues](https://github.com/Hiccup172/hivecraft-macro/issues?q=is%3Aissue%20label%3Aroadmap)

| Area | Features |
| --- | --- |
| Hive planner | [Bee hover tooltips](https://github.com/Hiccup172/hivecraft-macro/issues/1), [combo buffs and requirements](https://github.com/Hiccup172/hivecraft-macro/issues/2), [discovery rewards](https://github.com/Hiccup172/hivecraft-macro/issues/3) |
| Hive scanning | [Bee and gifted recognition](https://github.com/Hiccup172/hivecraft-macro/issues/4), [export a scanned hive to the website](https://github.com/Hiccup172/hivecraft-macro/issues/5) |
| Website | [Independent hosting and a custom domain](https://github.com/Hiccup172/hivecraft-macro/issues/6) |
| Automation | [Auto Mutation and Auto Jelly](https://github.com/Hiccup172/hivecraft-macro/issues/7), [collect combo rewards using selected slots](https://github.com/Hiccup172/hivecraft-macro/issues/8) |
| Player data | [Inventory counts](https://github.com/Hiccup172/hivecraft-macro/issues/9), [player stats](https://github.com/Hiccup172/hivecraft-macro/issues/10), [leaderboard results and usernames](https://github.com/Hiccup172/hivecraft-macro/issues/11) |
| Community | [Global Hivecraft leaderboard](https://github.com/Hiccup172/hivecraft-macro/issues/12), [player profiles](https://github.com/Hiccup172/hivecraft-macro/issues/13) |

Each issue has a checklist. To update the tracker, add the `in progress` label when work starts and close the issue as completed when it’s done.
