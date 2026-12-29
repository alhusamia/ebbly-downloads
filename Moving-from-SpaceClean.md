# Moving from the old Ebbly

Ebbly 1.0 is a new app. If you used the earlier Ebbly (version 3.0, or SpaceClean before it), remove the old app first, before you
install the new one. The new app can't see the old app's settings, and it never removes the old app by itself.

Do the steps in this order.

1. **Note your startup items.** In the old app, open the **Startup items** page and write down the items it switched off. The new
   app can't see that list, so you switch those items off again in the new app, on its Startup items page.
2. **Undo the old app's changes, inside the old app.** The new app can't read what the old one switched off, and the undo records
   are removed in the last step, so do this while the old app is still installed.
   - On the **Debloat** page, switch every item back on.
   - On the **Siri & Apple Intelligence** page, switch Apple Intelligence back on if the old app switched it off. This releases
     the old app's guard on it.
   - On the **Firewall** page, unblock every address you blocked.
3. **Switch off its helper and login item.** Open System Settings › General › Login Items & Extensions. Switch Ebbly off under
   "Allow in the Background" and remove it from "Open at Login".
4. **Quit the old app.** Choose Ebbly › Quit Ebbly, or press Command-Q.
5. **Remove its profiles.** Open System Settings › General › Device Management. Select each profile whose name starts with
   "Ebbly:" or "SpaceClean:" and click the minus button.
6. **Move the old app to the Trash.** In Finder, open Applications and drag Ebbly to the Trash.
7. **Optional: remove its folders. This cannot be undone.** Only do this once steps 1 to 3 are finished. These folders hold the old
   app's Debloat undo records, its Siri backups and the Siri settings it saved. Without them nothing can undo what the old app
   changed, in either app. In Finder, choose Go › Go to Folder and remove these if they are there:
   - `~/Library/Application Support/SpaceClean`
   - `~/Library/Logs/SpaceClean`
   - `/Library/Application Support/SpaceClean`. This one belongs to the system, so Finder asks for an administrator's name and
     password.

   Also optional, and not undoable: the old Firewall folder `/Library/Application Support/com.alhusamia.spaceclean` (it holds your
   blocked addresses and rules, and also asks for an administrator's name and password), the old preferences
   `~/Library/Preferences/com.alhusamia.spaceclean.app.plist`, and the old caches, the items named
   `com.alhusamia.spaceclean.*` in `~/Library/Caches`.

Then install the new Ebbly. macOS treats it as a different app, so it asks again for Full Disk Access and for its helper.
