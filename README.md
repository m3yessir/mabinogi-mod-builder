# Mooncrest

**Mabinogi Mod Builder with an adjustable FOV slider** · Built with **mabi-pack2** · Optional launcher integration powered by **Rua**

Choose your mods, adjust your FOV, and apply them together in one `.it` package. Mooncrest includes an Installed tab for reviewing and removing packages, saved selections, and optional Nexon account linking through Rua.

## Download

**Bundled mods:** Mooncrest 0.8.1 includes [Uiscias v1.66.0](https://github.com/Root50199/Uiscias/releases/tag/v1.66.0), with December 12 compatibility rebases for affected database mods, plus Mooncrest’s exclusive mods.

### [Download Mooncrest 0.8.1 beta](https://github.com/m3yessir/mabinogi-mod-builder/releases/download/v0.8.1-beta/Mooncrest-0.8.1.zip)

[Release notes](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.8.1-beta) · [All releases](https://github.com/m3yessir/mabinogi-mod-builder/releases)

Download **Mooncrest-0.8.1.zip** and extract the entire folder. The `mooncrest-app-v2` and `builder-data-v2` files are updater assets; GitHub’s **Source code** ZIP is not the ready-to-run app.

## What’s new in 0.8.1

- **December game-patch compatibility:** refreshes the item, race, title, production, and synthesis databases used by Main Title Hider, Shop Brownie Removal, both Bri HP Bars variants, Seed Icons, and Production Uncap.
- **Startup fix:** the combined package was confirmed working in game after resolving “Item data is invalid.” Mooncrest’s rebuilt output matches all 956 files in that successful test.
- **Existing behavior retained:** the original packer, FOV coverage, Rua helper, custom filenames, and other mod payloads are unchanged. No UI-layout experiments are included.

**After updating:** close Mabinogi and Rua, check for an app or mods update, restart Mooncrest if prompted, then **Apply mods** using your existing package filename. Updating Mooncrest alone does not rebuild an installed `.it`. Replace test packages rather than keeping overlapping copies.

## Previous update: 0.8.0

- **October 15 game-patch compatibility:** updated bundled mods to Uiscias v1.66.0 and refreshed Mooncrest’s title and brownie edits against the current game data. Existing FOV coverage is retained.
- **Custom package names:** choose your own name without a Mooncrest prefix. Mooncrest adds `_00001.it` when needed and preserves a valid numbered suffix. Invalid Windows filenames and the reserved `data_` prefix are rejected.
- **Clearer Apply confirmation:** review the exact filename and destination before replacing an existing package or installing a separate one. Other packages stay intact, and overlapping mods are blocked.
- **Load selections:** restores the package filename along with its saved mod checkboxes and FOV settings.
- **Reinstalling a package:** an old installation record no longer blocks reinstalling a package that was moved or removed.

**After updating:** close Mabinogi and Rua, use **Check for app update**, and restart Mooncrest when prompted. Then click **Apply mods** to rebuild your installed package with the new mod data. Updating the app alone does not replace the old `.it` file. Compatible 0.7.x users can use the signed updater without downloading a fresh full ZIP.

Rua is unchanged from 0.7.9. This remains a beta; not every mod or map variation has been individually tested in game.

## Previous update: 0.7.9

- **Security update:** verified Nexon game updates over HTTPS, stronger checks around the bundled Rua helper and game launch, and unused browser-cookie extraction code removed.
- **Account cleanup:** removing a saved account also clears the sign-in browser cookies; completed helper request files are cleaned up.
- **Performance:** fewer duplicate update requests, less work while dragging the FOV slider, and search refreshes after you pause typing.
- **Existing users:** use **Check for app update**, close Mabinogi and Rua, then restart Mooncrest when prompted. Sign in again only if asked. Compatible 0.7.x installations do not need a fresh ZIP.
- **Mods unchanged:** the existing packages and expanded FOV coverage remain the same as 0.7.8.

## Previous update: 0.7.8

- **Expanded FOV coverage:** 25 Tara camera/region files plus 79 additional files across 24 map folders, including Falias, Avon, Belfast/Scathach, Iria, and Uladh story/event variations. The FOV package now contains 605 files.
- **Uses your FOV slider:** the expanded test package was confirmed working at 110 FOV; release builds were checked at 60, 110, and 120. Not every map variation was individually tested.
- **Existing users:** update through Mooncrest, restart when prompted, then **Apply mods** with Mabinogi closed. No fresh full ZIP is required for 0.7.x users.
- **Test users:** remove `mooncrestTaraShadowFovTest_00001.it` and `mooncrestExpandedWorldFovTest_00001.it` before applying your normal build.

Some changes apply to shared ordinary, story, and event maps. Generated dungeon floors and special/cutscene cameras remain outside confirmed coverage; this is not whole-game support.

## Previous update: 0.7.7

- **Tailteann shadow-mission FOV:** seven map-camera variations and the southeast region now follow your FOV slider. The 110 FOV test was confirmed working in game; not every mission was individually tested.
- **Existing users:** check for app/mod updates in Mooncrest, restart when prompted, then **Apply mods** with Mabinogi closed. No new full ZIP is required for 0.7.x users.
- **Test users:** remove `mooncrestTailteannShadowFovTest_00001.it` before applying your normal build.

Shared ordinary-field and story instances may also change. Special cutscene cameras and generated dungeon floors remain outside this coverage.

## Previous update: 0.7.6

- **Backup storage:** automatically retain two mod undo steps and clean eligible older app backups and update downloads. Use **Installed → Backup storage** to view usage or clean old backups. Pending recovery and unrecognized older folders are preserved.
- **Responsive loading bar:** startup progress stays animated while Mooncrest opens, with elapsed time shown.
- **Restart Mooncrest / Later:** once 0.7.6 is installed, future update-ready prompts can restart the app for you. Close Mabinogi and Rua first.
- **Correct version label:** the title reads the installed app version automatically.

After upgrading, close Mooncrest normally once after the updated app opens to finish the signed launcher upgrade. The first activation may still use your previous launcher. In 0.7.6, mod data was unchanged from 0.7.5.

## Main Title Hider (0.7.5)

**Main Title Hider now covers family relationship labels, custom guild titles, and “the One with a Hunch who is,” while keeping character names visible.** Update your mod data, select Main Title Hider, and click **Apply mods** with Mabinogi closed.

The family and custom guild title definitions are omitted locally to skip their special formatting. This may also affect those entries in the title-selection menu. Other special titles may remain. No DLL injection or executable patching is used for this mod.

If you tested a combined title-test package, remove it from the game’s package folder before applying your normal selections. The public title mod does not include the test bundle’s other selected mods or FOV settings.

## Recent releases

| Version | Highlights |
| --- | --- |
| [0.8.1](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.8.1-beta) | December database compatibility; fixes “Item data is invalid” with refreshed mod databases. |
| [0.8.0](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.8.0-beta) | October 15 game-patch compatibility, Uiscias v1.66.0, custom package names, and clearer replace/separate-install confirmation. |
| [0.7.9](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.7.9-beta) | Rua security hardening, verified HTTPS game patching, account cleanup, and UI efficiency improvements. |
| [0.7.8](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.7.8-beta) | Tara shadow and expanded world/story/event FOV coverage; 104 added camera/region files. |
| [0.7.7](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.7.7-beta) | Tailteann shadow-mission camera variations and southeast-region FOV slider coverage. |
| [0.7.6](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.7.6-beta) | Backup cleanup, responsive startup progress, a restart button, and the correct version label. |
| [0.7.5](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.7.5-beta) | Expanded Main Title Hider for family labels, custom guild titles, and the One with a Hunch title. |
| [0.7.4](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.7.4-beta) | **Load selections** from a matching installed Mooncrest package, including its saved FOV settings. |
| [0.7.3](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.7.3-beta) | Visible startup/update progress, quicker startup when no update is pending, and a signed launcher upgrade. |
| [0.7.2](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.7.2-beta) | Clear restart instructions when an update is already downloaded, instead of a conflicting manual-download message. |
| [0.7.1](https://github.com/m3yessir/mabinogi-mod-builder/releases/tag/v0.7.1-beta) | Expanded indoor FOV, a separate app-update button, update-ready alerts, and compatible overlapping FOV/declutter changes. |

See [all release notes](https://github.com/m3yessir/mabinogi-mod-builder/releases) for details.

## Adjustable FOV

The slider covers supported outdoor maps and **255 fixed indoor regions**, including Tara Castle, the Arcana Association room, the Great Hall, and Guild Hall, with 63 room-variation files for supported interiors. Supported overlapping zoom and declutter mods keep their selected changes when the FOV override is applied.

Generated dungeon floors are not covered, and some included interiors have not been individually tested in game. The FOV feature uses .it packages and does not inject a DLL.

## Restore an installed package’s selections

Open **Installed**, select a matching Mooncrest-installed .it package, and click **Load selections**. Mooncrest restores its package filename, saved mod checkboxes, and FOV settings, then opens the Mods tab. This replaces your current selections; nothing is installed until you click **Apply mods**.

The package must match its saved installation record in that Mooncrest installation. Unknown or changed files, copied packages without a matching record, missing mods, and invalid FOV records cannot restore selections.

## Custom package names: replace or install separately

Set **Package filename** under **Package & Export**. For example, `MyMods` becomes `MyMods_00001.it`. A name already ending in a valid numbered suffix, such as `MyMods_00002`, keeps that suffix.

- **Replace an existing package:** load its selections or keep its existing filename. Review the replacement confirmation before applying.
- **Install a separate package:** choose a different filename. Existing packages are kept; Mooncrest blocks overlapping mods rather than silently replacing another bundle.

### Updating an existing installation

**You do not need to download the full ZIP again.** Close Mabinogi and Rua, use **Check for app update**, and close and reopen Mooncrest when prompted. In 0.7.0, use its combined **Check for mods update** or the startup check. After updating mod data, click **Apply mods** with the game closed to rebuild your selected package.

Users upgrading from before 0.7.3 may still see one slow startup with the old launcher. Once the updated app opens, close it normally once so the launcher upgrade can finish; subsequent launches show progress. Avoid repeatedly clicking the shortcut while it starts. Users on 0.6.x need a fresh full download for signed-update support.

## Getting started

1. Extract Mooncrest into a folder you can write to, outside Mabinogi’s `package` folder. Keep the extracted files together.
2. Open **Mooncrest.exe** normally.
3. Choose **Nexon**, **Steam**, or **Custom**, then select your Mabinogi installation folder. Mooncrest locates its package folder.
4. If you use Nexon, optionally connect your account to check game updates and launch through Rua. You can skip linking to use the mod builder. Steam users update and launch through Steam.
5. With Mabinogi closed, select your mods, optionally enable **Global FOV Override**, then click **Apply mods**.
6. For a linked Nexon installation, click **Play Mabinogi** and approve the Windows administrator prompt for Rua. Mooncrest itself runs normally. Cancelling the prompt cancels launch.

## Updates

Mooncrest checks for published mod and app updates at startup and periodically while idle. You can also use **Check for game update**, **Check for mods update**, and **Check for app update**. Game updates and Mooncrest updates are separate.

An update-ready popup appears when a newer app version has downloaded. App updates are applied when you reopen Mooncrest with Mabinogi and Rua closed. Updated mod data must be rebuilt and applied to update the installed package. Normal app updates preserve local settings in the **Data** folder. Eligible backups follow the retention limits described above.

### Signed updates

Starting with 0.7.0, Mooncrest verifies a digital signature before accepting app or mod-data updates. App signatures are checked again before installation. Updates with missing or invalid signatures are rejected. Only the public verification key is included in the download; the publisher’s private signing key is not distributed.

These update signatures are separate from Windows executable signing. They help reject unauthorized updates, but do not guarantee that software is vulnerability-free or protect a compromised Windows account.

## Managing your saved Nexon account

In the Nexon connection window:

- **Unlink** disconnects the account from Mooncrest while keeping Rua’s saved login.
- **Remove saved account** asks for confirmation, then deletes the selected local Rua credential and profile. This also affects standalone Rua using that profile on the same Windows account. You will need to sign in again to use it.

Removal also clears Rua’s embedded sign-in browser cookies. It does not delete your Nexon account, revoke sessions on Nexon’s servers, or clear cookies in your regular web browser. Account linking remains optional.

## Credits

- **m3yessir** — Mooncrest and exclusive mod releases. The name is inspired by Tiara Moonshine.
- **[Rii / riistar — Rua](https://github.com/riistar/Rua)** — optional Nexon sign-in, game updates, and launching. Included with the author’s permission.
- **[Root50199 and Uiscias contributors](https://github.com/Root50199/Uiscias)** — credited mod groups and variants, with original authors and documentation included.
- **[regomne](https://github.com/regomne/mabi-pack2) and [ShaggyZE](https://github.com/shaggyze/mabi-pack2)** — mabi-pack2 archive tooling.

Full credits, mod documentation, and dependency notices are included in **CREDITS.md**, **docs**, and **tools**.

No personal account profiles, credentials, saved user settings, or logs are included in the release download. Mooncrest remains a beta and an unofficial fan project, unaffiliated with Nexon.
<img width="1040" height="938" alt="image" src="https://github.com/user-attachments/assets/03adb4b4-ae6c-4547-9db3-416c96042a35" />
<img width="1029" height="934" alt="image" src="https://github.com/user-attachments/assets/1a96bd2b-a3f2-47e6-87ee-c0c21c8321c9" />
