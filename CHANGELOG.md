# Changelog

## [Unreleased]

## [1.8.0] - 2026-12-16

### Added
- **Fill a recipe's blanks from the InBox.** When a recipe asks for its blanks, each one now has an arrow button (or press Alt+Down) that lists your latest text clips from the InBox. Pick one to put it in that blank, so details you copied before pasting the recipe don't have to be typed again. You can still type an answer, or change one you picked.

## [1.7.3] - 2026-12-12

### Fixed
- **Pictures copied in a browser paste into a folder or the desktop as a file.** Vivaldi, Chrome and Edge copy a picture with a note of the page it came from, and KlipShot then didn't make a file of it.

## [1.7.2] - 2026-12-11

### Fixed
- **A recipe waiting for Ctrl+V survives a visit to a folder or the desktop.** Clicking a folder or the desktop on the way to your app made the next Ctrl+V paste the recipe with its blanks still in. Now the recipe waits as it should, and Ctrl+V in a folder asks for the blanks first, then saves the filled-in text as a file.
- **Paste plain text works in a folder or on the desktop.** Ctrl+Shift+V there could paste nothing, lose your formatted copy, or leave PowerPaste on the same clip. Now it saves the plain text as a file, then puts your formatted copy back.

## [1.7.1] - 2026-12-11

### Fixed
- **Pasting into a folder or the desktop works for screen clips and copied text.** In 1.7.0, a screen clip often wasn't made into a file, and text copied from a browser or most other apps never was, because it had formatting. Now both are. The text's formatting stays on the clipboard as it was, so pasting it anywhere else keeps it. Copies that also hold Word's or Excel's embedded objects are still left as they are.

## [1.7.0] - 2026-12-11

### Added
- **Paste into a folder or the desktop as a file.** Take a screen clip, click a folder or the desktop, and press Ctrl+V: it's saved there as a PNG file. Text becomes a .txt file named after its first words, and a lone web address becomes a shortcut. It works for KlipShot's own clips and screen clips, and for copies of plain text or a picture from other apps. A copy with formatting, such as from Word or a web page, isn't turned into a file there, so nothing about it is lost; paste it from KlipShot instead to get the file. Copies that apps mark as private, as password managers do, never become files. Explorer handles the file itself, so a name already in the folder gets "(2)" and Ctrl+Z takes the file away again. Other apps never see the file, so pasting anywhere else works as before. Turn it off under Tools → Settings → Pasting.

### Fixed
- **Screen clips always make the copy sound.** After you copied text, the next screen clip was saved silently.
- **A failed update can't leave KlipShot missing.** If the new KlipShot.exe couldn't be put in place and the old one couldn't be put back either, KlipShot now tries again, and if that still fails, it tells you where your copy is and how to get it back.

## [1.6.4] - 2026-12-07

### Fixed
- **One notice at a time for apps running as administrator.** The first such app you met during PowerPaste, or with a recipe waiting, showed two notices in a row, and the second hid the first. Now only the one about PowerPaste or the recipe shows, and the general note about KlipShot's keys waits for another time.

## [1.6.3] - 2026-12-07

### Fixed
- **A waiting recipe asks for its blanks on the same paste keys PowerPaste counts.** An app's own Ctrl+Shift+V (Paste without formatting) or Ctrl+Alt+V, when it isn't one of KlipShot's keys, used to paste the recipe with its {{blanks}} in. Now it asks for them first, as Ctrl+V does.
- **Saving a screen clip to a folder that can't be written to** says so in a plain message, as saving an image clip does, instead of a general KlipShot error.

## [1.6.2] - 2026-11-19

### Fixed
- **PowerPaste no longer skips a clip when something else is copied.** Copying in another app, pasting or copying a clip from KlipShot, or taking a screen clip during PowerPaste used to push PowerPaste's next clip aside, and it was never pasted. Now PowerPaste stops and says so, and Ctrl+V pastes what you just copied.
- **PowerPaste warns about apps running as administrator.** Windows hides Ctrl+V in those apps from KlipShot, so each paste there was the same clip. A notice now says so the first time such an app comes to the front.
- **PowerPaste counts Shift+Insert as a paste**, as recipes do, and no longer counts a Ctrl+V typed in KlipShot's own windows, such as the quick paste search box.
- **Paste plain text on a waiting recipe.** The recipe now goes on waiting for the next Ctrl+V, {{clipboard}} is what you copied before the recipe, the filled-in text is saved as a clip, and pasting it as it is no longer fails.
- **Paste plain text keeps a new copy.** Something copied during the half second after a plain paste is no longer replaced by the earlier formatted copy.

## [1.6.1] - 2026-11-19

### Fixed
- **Paste plain text works with PowerPaste.** While PowerPaste was on, Ctrl+Shift+V could paste the next clip with its formatting and leave PowerPaste out of step. Now it pastes the current clip as plain text and moves on to the next one, as Ctrl+V does. Opening quick paste with its key no longer moves PowerPaste on either.

## [1.6.0] - 2026-11-18

### Added
- **Paste plain text with Ctrl+Shift+V.** In any app, Ctrl+Shift+V pastes what you copied without its formatting. Nothing is saved as a new clip, and what you copied keeps its formatting for the next Ctrl+V. Change the key, or turn it off, in Tools → Settings → Keys. If quick paste already uses Ctrl+Shift+V, it keeps it, and paste plain text starts with no key.

## [1.5.1] - 2026-11-15

### Changed
- KlipShot.exe, the setup and the uninstaller are now code-signed: Windows shows the publisher as Bruce David Maloney instead of "Unknown publisher".

## [1.5.0] - 2026-11-11

### Added
- **Filter search by kind and date.** Click **All clips ▾** next to the search box to show only text, images, files or text with links, and only clips copied today, yesterday, in the last 7 or 30 days, or longer ago. It works with or without search text, and Esc clears it with the search.

## [1.4.0] - 2026-11-11

### Added
- **Paste tables as Markdown, HTML or for Excel.** Copy a range from Excel or a table from a web page, and Paste as text offers **Markdown table** and **HTML table**, ready for GitHub, chat apps, AI chats, wikis and email. It works the other way too: a Markdown table or HTML table code pastes into Excel cell by cell with **Table for Excel (tab-separated)**. Columns of numbers line up on the right in Markdown. These choices only appear when the clip is a table. Formulas and cell formatting aren't carried over, only the text in each cell.

## [1.3.2] - 2026-11-09

### Fixed
- **Network paths with spaces are found whole.** Show links stopped `\\server\share\Work Projects\plan.docx` at the first space unless it was in quotes. Now KlipShot asks the server which part exists, in the background so the window never pauses, and waiting up to 3 seconds so a server Windows has to connect to first is still found. A server that doesn't answer in time is skipped for a minute, and its paths end at the first space as before.

## [1.3.1] - 2026-11-06

### Added
- **Edit button in the preview.** With an image clip selected, click **Edit** next to the zoom buttons above the preview to mark it up, instead of right-clicking the clip. Ctrl+E and the right-click menu still work.

## [1.3.0] - 2026-11-06

### Added
- **Screen clips keep the text that was on screen.** When you clip a region, KlipShot asks the apps under it for their text and keeps it with the clip, so search, Show links and Copy text from image get it exactly, where reading the picture could misread links, emails, tracking numbers and file paths. It works in browsers, Word, Notepad, terminals and File Explorer's file list, among others; anything else is read from the picture as before. Turn it off under Tools → Settings → Screen clips.

## [1.2.1] - 2026-11-06

### Fixed
- **Copying something again moves it to the top again, as before 1.2.0.** 1.2.0 turned **Move a clip to the top when it's copied again** off at first, so repeated copies were saved twice. It's on again; untick it in Tools → Settings → History to save repeats as new clips. In folders, a repeated copy is still always a new clip.

## [1.2.0] - 2026-11-06

### Added
- **Number stamps in the markup editor.** The new Numbers tool (**N**) places numbered circles, 1, 2, 3 and so on, with each click, for step-by-step instructions. Undoing or deleting the last one gives its number back.
- **Save an image clip as a file.** Select an image clip and press **Ctrl+S**, or right-click it → **Save image as file**, to save it as a PNG. Or drag it out of KlipShot into a folder, the desktop or an email.

### Changed
- **Copying something again saves it again, unless you choose otherwise.** Copying something that's already further down the InBox used to move that clip to the top. It's now saved again as a new clip, at the top. To have it move the clip you already have instead, turn on Tools → Settings → History → **Move a clip to the top when it's copied again**. In folders, a repeated copy is always a new clip, so folders stay as you arranged them. Copying the same thing twice in a row is still saved once.

## [1.1.1] - 2026-11-06

### Fixed
- **No missing first beep on Citrix and other remote desktops.** With **Keep the sound ready so no beep is missed** on, Citrix could still pause its sound after a while of silence, so the first beep after a pause was lost. KlipShot now plays a faint pulse, far too quiet to hear, every 10 seconds to keep the sound awake. Change how often under Tools → Settings → Sounds and look: if the first beep after a pause is still missing, choose a shorter time.

## [1.1.0] - 2026-11-05

### Added
- **Screen clips straight to the clipboard.** Turn on Tools → Settings → Screen clips → **Copy screen clips straight to the clipboard, without the editor**, and every screen clip (region, whole screen, delayed, scrolling) is saved in the InBox and put on the clipboard at once, ready to paste. A short "Copied to clipboard" note shows at the bottom right. To mark one up later, select it and press **Ctrl+E** (Edit image).

## [1.0.0] - 2026-11-04

KlipShot 1.0. Thank you to everyone who used the 0.9 versions and said what wasn't right. This release is mostly small fixes found in a last full check before 1.0.

### Fixed
- **KlipShot says so when it tidies up at start.** After a lot of picture clips are deleted, KlipShot compacts its database the next time it starts. With a big database that takes a few seconds, and nothing showed meanwhile, so it could look as if KlipShot hadn't started. A small "Tidying up your clips..." notice now shows until it's done.
- **PowerPaste skips image clips deleted during a run.** It used to put nothing on the clipboard when it reached one; it now goes on to the next clip.
- **Each screen clip key stops only its own clip.** The delayed clip key no longer stops a scrolling clip, and the scrolling clip key no longer cancels a countdown. Pressing a key again, or Esc for a scrolling clip, still stops it.

## [0.9.38] - 2026-11-03

### Added
- **Check for updates in the tray menu.** Right-click the tray icon and choose **Check for updates...**. It checks as Help → Check for updates does, without opening the window.

### Fixed
- **Update questions come to the front.** With the window closed, as when you click the "update available" notice, the questions could open behind other apps. They now show in front, in the middle of the screen.

## [0.9.37] - 2026-11-03

### Changed
- **Clean up links handles shopping links.** Amazon, eBay, AliExpress, Walmart and Etsy product links are cut down to just the product, so a long Amazon search-result link pastes as `https://www.amazon.com/dp/B0H2C4RDN6`. A chosen variant and affiliate tags are kept. Other pages on those sites, and YouTube links, lose only their tracking tags, and links KlipShot doesn't recognise are never rebuilt. A full stop or bracket after a link is no longer taken as part of it.
- **Clean up links knows more sites.** Target, Best Buy, LinkedIn, X (Twitter), Instagram, TikTok, Reddit and Spotify links lose their share and tracking tags. Redirect links from Google search results, Facebook, Instagram, Outlook Safe Links, YouTube, LinkedIn and Reddit are swapped for the real link they lead to.
- **Clean up links says what it did.** A notice after pasting tells you how many tracking tags and redirects it removed.

## [0.9.36] - 2026-11-03

### Changed
- **A copied recipe asks for its blanks when you paste it.** Copy, Ctrl+C, and a double-click when it's set to copy now put a recipe on the clipboard as it is, just as they do any other clip. The next Ctrl+V (or Shift+Insert) in your app asks for the blanks, as quick paste does, and pastes the recipe filled in. The filled-in text is also saved in the InBox. In 0.9.35 they asked straight away, when you only meant to copy it. KlipShot watches for that one paste only while the recipe is on the clipboard. An app running as administrator hides Ctrl+V from KlipShot, so there a notice offers to fill the blanks in first. The guide's Recipes section has the details.

## [0.9.35] - 2026-11-03

### Added
- **Help → What's new.** Opens the full list of changes in every version, so you don't have to look for it on GitHub.

### Fixed
- **Copying a recipe asks for its blanks.** Copy, Ctrl+C, and double-click when it's set to copy put a recipe on the clipboard with its {{blanks}} still in, so pressing Ctrl+V in your app pasted {{name}} instead of asking for it. They now ask first, as Paste does, and put the filled-in text on the clipboard. Cancel leaves the clipboard as it was.

### Changed
- **Recipes leave code alone.** Double braces that belong to template or CI code are no longer taken for blanks, so copying them doesn't bring up the window asking for them. That covers a name with `.`, `(`, `=` or `"` in it, such as `{{ user.name }}`; one starting with `#` or `/`, such as `{{#each}}`; `{{0}}`; `${{ secrets.TOKEN }}`; and `{{{raw}}}`. A recipe that used a dot in a blank's name, such as `{{ref no.}}`, now needs it taken out. The guide's Recipes section lists the rules.

## [0.9.34] - 2026-11-03

### Added
- **Reshape boxes, arrows, highlights, blurs and crops in the image editor.** With the Select tool, click a mark and drag one of the small squares around it. A box, highlight or blur has one on each corner and side, and an arrow one at each end, so you can re-aim it without redrawing it. Before, only text could be resized.
- **Adjust a crop.** With the Crop tool, the whole picture shows with the cut-off part dimmed, and the crop has handles to drag its edges in or out. Before, a crop that was a little off had to be undone and drawn again.

## [0.9.33] - 2026-11-02

### Changed
- **Screen clips find faint pane borders.** Where a dark theme sets a menu or sidebar off from the page by only a slightly different shade, as in Plex, the screen clip now outlines each one as its own pane, and dragged regions snap to that line.
- **Screen clips outline thin bars.** A banner, toolbar or header bar only 24 pixels tall, such as the orange banner along the top of a store's page or the bar with a site's logo and search box, is now outlined as its own pane when it's long enough not to be a button.
- **Screen clips ignore what a page hides.** Pop-ups a page keeps but doesn't show, such as Amazon SiteStripe's, and a hover preview that has just faded no longer stop the panes you can see from being outlined. On YouTube, the videos under a closed preview can be picked one by one again.
- **The middle of a window by the taskbar can be outlined.** A pane running down to a window's bottom edge, such as the chat in the Claude app, was skipped because the taskbar touched it.

## [0.9.32] - 2026-11-02

### Added
- **A notice says when KlipShot's keys can't work.** Windows doesn't pass keys like F9 and Ctrl+Alt+V to KlipShot while an app running as administrator is in front, so pressing them there did nothing, with no sign of why. The first time such an app comes to the front, a notice now says so. Click the taskbar first, or start the clip from the tray icon. The guide's Troubleshooting section explains more.

## [0.9.31] - 2026-11-02

### Added
- **PowerPaste stops by itself after 2 minutes without a paste**, so a forgotten PowerPaste doesn't keep changing what Ctrl+V pastes. A notice says when it stops. To change the wait (15, 30 or 45 seconds, 1 or 2 minutes, or Never), click the notice, or use **Stop PowerPaste after no paste for** in Tools → Settings → Pasting.
- **The tray icon shows when PowerPaste is on**, with an orange dot, and its tooltip says how far along you are, such as 3 of 10.

### Changed
- **The welcome note mentions quick paste and Settings.** It says that Ctrl+Alt+V picks a clip while you're typing in any app, without opening KlipShot's window, and that Tools → Settings is where you change KlipShot's keys, how pasting works, backups and much more.
- **The "key in use" notice opens Settings.** When KlipShot starts and another program already has one of its keys, click the notice to go straight to Tools → Settings → Keys and pick a different key.

## [0.9.30] - 2026-11-02

### Added
- **Zoom in and out on image clips.** In the preview pane and in the image editor, hold Ctrl and turn the mouse wheel, use Ctrl+= and Ctrl+-, or click the zoom buttons. The spot under the mouse stays where it is. Ctrl+0, or clicking the percentage, goes back to the usual size. This helps with long scrolling clips, which can be hard to read at the size they open at. Each clip opens in the preview at its usual size.
- **Resize text in the image editor.** With the Select tool, click a text, then drag the small square at its corner to make it bigger or smaller. Picking a line width or a colour while a text is selected changes that text too. Before, the only way to fix a text's size was to delete it and type it again.

## [0.9.29] - 2026-11-01

### Fixed
- **Pasting into an app running as administrator now says why nothing happened.** Windows blocks KlipShot's Ctrl+V there without any error, so the paste just seemed to fail. A notice now says so. The clip is on the clipboard, so pressing Ctrl+V yourself works.

## [0.9.28] - 2026-10-31

### Changed
- **The Smart actions guide is easier to read.** It has a table of what each link does and clearer sections, and it splits up the long part on dates.

### Added
- **Smart rules to try.** The guide now has ready-made rules for everyday things like Amazon orders, flights, VINs and ISBNs.

## [0.9.27] - 2026-10-31

### Fixed
- **Copying the same thing again in another folder now saves it there.** If your last copy was in the InBox and you opened a folder and copied it again, KlipShot beeped twice and saved nothing. It now lands in the open folder, or in the InBox if that folder is locked. The beep matches what happens.

## [0.9.26] - 2026-10-31

### Fixed
- **Quick paste stays still as you switch folders or search.** Near the bottom of the screen the list moved up and down with the number of clips it showed. It's now always the same height.

## [0.9.25] - 2026-10-31

### Added
- **File and folder paths are smart actions.** Show links finds paths on your PC that exist, network and USB paths, and paths such as `%AppData%\KlipShot`. Clicking one shows it in File Explorer, and a file is selected, never run.
- **Dates and times are smart actions.** `Lunch Tue Nov 4 at 2pm`, `next Tuesday` or `tomorrow at 3pm` opens a new Google Calendar event, named after the line the date is on. Words like "tomorrow" count from when the clip was copied.
- **Tracking numbers are smart actions.** UPS, USPS and FedEx numbers open the carrier's tracking page. FedEx numbers need "FedEx" just before them.

- **Quick paste can switch folders.** Tab and Shift+Tab go through your folders, or click the folder's name at the top of the list. It opens on the InBox each time.
- **Your own smart actions.** Tools → Settings → Smart rules turns any regular expression into a clickable link, such as a ticket number that opens its page. There's a box to try a rule out before saving it.

### Changed
- **Clicking a Wi-Fi QR code connects to the network.** Windows saves it but won't join it by itself later, and KlipShot asks before replacing a saved network with the same name. **Copy to a new clip** still gets the details.
- **Much faster with many image clips.** Pictures now have their own place in the database, so listing, pinning and reordering clips no longer reads every picture. The first start after updating moves them, with a small notice on screen meanwhile. That takes about half a minute for 500 MB of clips, and the database from before is kept as `KlipShot.before-v2.db`. An older KlipShot can still open your clips afterwards, but won't show the pictures.
- **Arrowing through long text clips is smoother.** Links in long clips are looked for in the background.
- **Search is quicker on very long clips.** In clips over 100,000 characters it matches letters ignoring case, without language rules such as treating accented letters alike.
- **PowerPaste is steadier.** It watches for Ctrl+V on its own thread, so a slow clipboard can't lag your typing or make Windows stop telling it about the keys.
- **A clipboard held by another app freezes KlipShot for less time:** about 3 seconds at most instead of about 11.
- **Copying with sounds off is lighter.** KlipShot no longer reads the clipboard straight away just to pick a beep.
- **Importing a portable copy checks it first,** as restoring a backup does: it says so if the file isn't a KlipShot database or came from a newer version.
- **`KlipShot.log` stays small.** It keeps about the last megabyte.

### Fixed
- **KlipShot no longer deletes other programs' `.part` files.** At every start it removed all `.part` files from the backup folder, so choosing Downloads could delete unfinished browser downloads. It also leaves alone files that only look like its backups, such as your own `KlipShot-old.db`.
- **Pinning a clip with unsaved edits no longer breaks the list.** It showed an error and the clip disappeared from the list until the folder was opened again. Your edit is now saved first, as it is for pasting or moving, and the saved clip is pinned.
- **The InBox limit no longer removes a clip while you're editing it.** A new copy arriving could cause the same error. The clip stays until you've saved or undone your changes.
- **Moving clips into a full InBox now says what will be deleted, and asks first.** Before, the next copy deleted the oldest clips with no warning.
- **Remove extra spaces now removes them.** It only trimmed the ends of each line, so `a    b` stayed as it was.
- **Pasting now says so when the app you were in has closed,** instead of doing nothing. The clip is still on the clipboard.
- **A link followed by thousands of brackets or dots no longer freezes the window.**
- **A copy KlipShot can't read no longer blames another app.** The notice said the clipboard was locked whatever went wrong.

## [0.9.24] - 2026-10-30

### Added
- **Start PowerPaste from quick paste.** Right-click a clip in the list and choose to go down or up from it, without opening KlipShot's window. If you've typed a search, it pastes only the matching clips.

### Changed
- **PowerPaste's choices now say down or up the list**, not older or newer clips, because clips can be rearranged.

## [0.9.23] - 2026-10-30

### Added
- **Copies that apps mark as private aren't saved.** Password managers usually mark what they copy so clipboard tools leave it out, and KlipShot now does. To save those copies too, untick **Don't save copies that apps mark as private** in Tools → Settings → History. They'd then be kept unencrypted like every other clip.

### Changed
- **KlipShot starts faster and uses less memory.** `KlipShot.exe` is no longer compressed, so it takes more disk space (about 200 MB), but the setup download is smaller.
- **A copy over 50 MB isn't saved.** It stays on the clipboard to paste, and a notice says why. Everything about a clip that size is slow, and it would stay in the database.
- **KlipShot does less while it's hidden.** A copied image is only decoded and checked for QR codes when you open the window, and clips only keep their picture in memory while they're on screen.
- **Faster with many clips or folders.** Typing in the search box and most copies no longer rebuild the folder list, and deleting or moving many clips at once is much quicker.
- **KlipShot keeps pointing "start when I sign in" at the copy that set it.** Running another copy, such as a portable one, used to take the entry over. It's now only updated if the exe it points to has gone.

### Fixed
- **Deleting a folder no longer loses its clips.** They went to the bottom of the InBox, where the next copies trimmed them away. They now go to the top, the InBox list shows them straight away, and if that takes the InBox over its limit, the question says how many of the oldest clips will go.
- **Copying the same text again with different formatting keeps the new formatting.** The newest copy's formatting replaces the old, so what you paste matches what you copied last.
- **A damaged database no longer leaves KlipShot running with no window or tray icon.** Starting it again only said it was already running. It now says what's wrong, offers to restore a backup, and quits.
- **Restoring a backup or importing a portable copy can't trip over the old copy still closing.** The clips KlipShot had are kept with any changes not yet written into the main file.
- **Quitting, updating, restoring or importing asks first about unsaved screen clip markup.** Before, No still threw the clip away when quitting. During an update, a question left unanswered could leave KlipShot closed and not updated.
- **Ctrl+V is no longer sent to the wrong window.** If Windows won't switch back to your app, the clip stays on the clipboard and a notice says so. KlipShot also waits a moment for Shift, Ctrl or Alt to be let go before pasting.
- **A folder that's just been deleted can't reopen.** A click still being handled could open it, and new copies then went where they couldn't be seen.
- **The uninstaller's "delete my clips" leaves nothing behind.** The copies KlipShot keeps before a restore, an import or a database upgrade are deleted too.
- **An edited image is no longer lost if its folder is deleted while the editor is open.** It's saved in the InBox instead.
- **Changing the InBox size no longer overstates how many clips will go.** Pinned clips were counted, but they're never removed.
- **Clean up links removes HubSpot tracking too**, such as `_hsenc` and `_hsmi`.
- **Folder paths with a `;` in them work** for backups, restoring and importing.
- **The screen clip editor shows the tool you picked in the Classic theme**, which could keep the colour of the theme before it.
- **The check for a repeated copy works when the clocks go back** or when you change time zone.

## [0.9.22] - 2026-10-30

### Added
- **Recipes.** Put blanks in a text clip, such as `Hi {{name}}, your order {{clipboard}} ships {{date+3}}`. When you paste it, a small window asks for the blanks, and `{{clipboard}}`, `{{date}}`, `{{date+3}}` and `{{time}}` fill themselves in, in the format you pick in Tools → Settings → Pasting. The clip itself isn't changed.
- **Show links.** When a clip has web links, email addresses, US street addresses or phone numbers in it, a **Show links** button appears above the preview. Click it and they become clickable: links open in your browser, email addresses in your mail app, street addresses in Google Maps and phone numbers in your calling app. It works on image clips too, with each one marked on the picture, and QR codes in images are read as well. Right-click one to copy just that link or address to a new clip. In quick paste, right-click a clip to see them. Nothing pops up, and clips still paste exactly as copied. Turn it off, all or by type, in Tools → Settings → Smart actions.

## [0.9.21] - 2026-10-29

### Added
- **Move to top or bottom.** Right-click a clip and choose **Move to → Top** or **Bottom** (also in the Edit menu, or press Alt+Home or Alt+End) to send it to the top of the list, just below any pinned clips, or to the bottom. Works on several clips at once and keeps their order. Pinned clips move within the pinned ones.

### Changed
- **Move to folder is now Move to**, with Top and Bottom at the start of it, then your folders.

## [0.9.20] - 2026-10-29

### Added
- **Folders inside folders.** Right-click a folder and choose **New folder inside**, or drag a folder onto another one. Click the arrow beside a folder to show or hide what's inside; KlipShot remembers which ones are open. Move to folder lists them indented under their parent. Deleting a folder moves the folders inside it up a level. The InBox still can't hold folders. (An older KlipShot shows them all at the top level.)
- **You can see where a drag will drop.** A line shows where a clip will land between two others, or where a folder will go; a box shows the folder it will go into. The clip or folder you're dragging fades, and its name follows the mouse. The list scrolls when you hold a clip near its top or bottom.

### Changed
- **Dropping a clip on the bottom half of a row now puts it below that clip**, and the top half above it, as the line shows. Before, it always took that clip's place.

## [0.9.19] - 2026-10-29

### Changed
- **Saving an edited text clip makes a new clip and keeps the original.** The new clip goes just above the original, in the same folder (pinned too, if the original is), and is selected, so the list doesn't jump. Saving again while you're still on the new clip updates it instead of making another. A formatted original keeps its formatting; the new clip is plain text.
- **Edited images go just above the original too.** Copy in the markup editor, after Edit image, used to save the result at the top of the list as if copied from KlipShot. It now goes just above the original, keeps the original's app, is selected, and is on the clipboard ready to paste. New screen clips still go to the top.

### Fixed
- **Ctrl+Z while editing a clip's text stops at the clip as it was.** Pressing it again used to bring back the text of the clip you looked at before. That text was then saved over the clip you were editing as soon as you clicked away.
- **Copies aren't lost when another app keeps the clipboard busy.** Some apps, such as Excel, Remote Desktop and some password managers, hold the clipboard for a moment after you copy. KlipShot could then show a "KlipShot error" message, or quietly not save the copy. It now waits and tries again a few times. If the clipboard is still locked after that, a notice says the copy wasn't saved, instead of an error message.
- **Pasting or copying a clip from KlipShot no longer saves it again as a new copy.** With a big picture, or a busy clipboard, the clip could jump to the top of the list with the other app's name and play the copy sound. And a copy you made right after pasting from KlipShot is now always saved; before, a copy within less than half a second could be missed.
- **Copying a big picture no longer makes KlipShot stutter.** Turning it into PNG and making its thumbnail now happen in the background.

## [0.9.18] - 2026-10-29

### Added
- **Quick paste.** Press **Ctrl+Alt+V** while you're typing in any app, and a small list of your InBox clips opens right at the text cursor, so you don't have to switch to the KlipShot window. Type to search, use the arrow keys or the mouse wheel to pick a clip and press Enter to paste it. Right-click a clip to paste it as plain text or with another Paste as text change. Esc or clicking away closes it. In apps that draw their own text cursor, such as many browsers, the list opens at the mouse instead. Ctrl+Alt+V is Paste Special in Word and Excel; pick a different key (or none) in Tools → Settings → Keys.
- **One page for all of KlipShot's keys.** Tools → Settings → Keys lists quick paste and the four screen clip keys, each with a picker and whether it's working. If another program has one of them, it says so; close that program and click **Try again**. When KlipShot starts, one notice now names every key that's in use elsewhere.

### Changed
- **The README is short now, and the full instructions moved to a new [KlipShot guide](GUIDE.md)**, arranged by task. Help → How to use KlipShot opens the guide. It also covers things the README had missed, such as all four screen clips in the tray menu and the keys that work in any app.
- **The screen clip keys moved** from Tools → Settings → Screen clips to the new Keys page. How long a delayed clip waits is still under Screen clips.
- **The "From app" name is right for Store apps.** Clips copied from apps such as Calculator or Settings were saved as coming from "Application Frame Host", the Windows process that holds those apps' windows; they now show the app's own name. Apps whose name was their file name, such as the new Notepad ("Notepad.exe"), now show just "Notepad".
- **KlipShot now marks your clips' database with a version number**, so later versions can upgrade it safely. If you go back to an older KlipShot after using a newer one, it warns you that some newer things may be missing, and it won't restore a backup made by a newer version. When a future version changes the database, KlipShot first saves a copy of it as it was (KlipShot.before-v2.db and so on, next to KlipShot.db; only the latest is kept), and the change is all or nothing, so a failed upgrade leaves your clips as they were.
- **Copying something again moves its clip to the top** instead of saving it a second time. The clip gets the new copy's time and app. This works in the InBox and in the folder that's open; a clip in another folder stays where it is, and a new one is saved.
- **When the InBox is full, the clips at the bottom of the list go first.** Before, the clips that were copied longest ago went first, even if you had dragged them up the list or moved them back from a folder. Pinned clips and clips in folders are still kept for good.

## [0.9.17] - 2026-10-28

### Added
- **Keep the sound ready so no beep is missed.** A new setting in Tools → Settings → Sounds and look, off at first. Turn it on if copy beeps are sometimes missing, as can happen when KlipShot runs on a remote desktop or VDI: their sound often drops short beeps that come after a quiet spell. KlipShot then plays silence all the time, so each beep goes straight through. Windows sees sound playing, so the PC may not go to sleep by itself, and Bluetooth headphones stay connected and use battery.

## [0.9.16] - 2026-10-28

### Fixed
- **Copy beeps are easier to hear.** On some PCs the beep was sometimes silent, because the speakers or headphones were still waking up when it played and it was over before they did. KlipShot now gives them longer to wake up and makes the beeps a little longer, so they can be heard even if the start is cut off. The beep comes about a fifth of a second later than before.

## [0.9.15] - 2026-10-27

### Fixed
- **Scrolling clips work in Plex** and other web apps whose background stays put while the page scrolls over it. Plex shades its background a little darker towards the bottom of the window, so nothing lined up exactly and the clip stopped after the first screen. Scrolling clips also cope better with pages that rearrange themselves on the first scroll, such as a top bar that hides as soon as you scroll: KlipShot scrolls back and starts again instead of stopping.

## [0.9.14] - 2026-10-27

### Added
- **Scrolling clips.** **Clip a scrolling region** in the tray icon's menu (and a key in Tools → Settings → Screen clips, none at first) lets you pick the part of a window that scrolls, then scrolls it down and joins it all into one tall clip: a whole web page, document or chat. Headers and toolbars that stay put are kept once. Side menus and columns that stay put (YouTube's menu, Facebook's shortcuts and contacts, Craigslist's filters) and the page's scrollbar are left off, so clicking a whole web page works as well as dragging inside the part that scrolls. It waits for posts and videos that load as you scroll, and keeps the mouse over the scrollbar so videos don't start playing under it. It stops at the end of the page, or when you press Esc or the key again. A tall clip opens in the editor at a readable size and scrolls there.
- **Delayed screen clips.** **Clip a region in 5 seconds** in the tray icon's menu counts down in a corner of the screen, then freezes it as F9 does, so you have time to open a menu or bring up a tooltip first. The countdown doesn't take the focus, so menus stay open. In Tools → Settings → Screen clips you can give it a key (none at first) and choose 3, 5 or 10 seconds. Pressing the key again during the countdown stops it.
- **Copy text from image.** Select an image clip and press Ctrl+T (or right-click it → Copy text from image) to copy the words in it. They're saved as a text clip too, and the image clip stays as it was. The text is read by Windows on your PC, in the languages set up in Windows.
- **Search finds image clips by the words in them.** KlipShot reads the text in each image clip a moment after it's copied, and in the image clips you already have the first time this version starts.
- **Restore a backup from Settings.** **Restore a backup...** under Backups in Tools → Settings lets you pick a backup, asks first, then restarts KlipShot with that backup's clips, folders and settings. Before, this meant quitting KlipShot and copying files by hand. Your backup settings stay as they are, and what was there before is kept as `KlipShot.before-restore.db`, so you can restore that to undo it.

## [0.9.13] - 2026-10-27

### Fixed
- **Panes in Windows Terminal.** After F9, pointing inside Windows Terminal outlined the whole window, as if it were all title bar. Now its contents are outlined, and only the tab bar's empty space and buttons take the whole window. Other apps that draw their own title bar the same way benefit too.

### Changed
- **The pane outline keeps up with the mouse in slow apps.** After F9, KlipShot remembers what each app has told it about its layout while the picker is open, instead of asking again at every move. In Electron apps (LM Studio, Discord, VS Code…) and Word, where asking takes up to half a second, the outline now follows the mouse many times faster. The panes picked are the same. Finding panes in the picture is also much faster, most of all in apps full of photos or thumbnails (ON1 Photo RAW, model and photo libraries), where it took up to 0.4 seconds a move. And in every app, the outline now keeps moving with the mouse instead of waiting for it to stop (this was most noticeable in Excel).

## [0.9.12] - 2026-10-27

### Changed
- **Clicking to clip a pane picks better panes.** A list, table or tree (such as KlipShot's own clip list, or a file list) is now outlined whole, rather than a row, a cell or a few rows of it. A picture is outlined whole too. Web pages in Chrome, Edge and Vivaldi are now seen inside, down to their tables and sidebars, where before only the whole page was found. A pane is no longer outlined across two parts of an app (a toolbar and the table under it, say). And the outline no longer flickers between two panes while the mouse moves inside one: it changes only once it's sure. In web pages, hidden layers (such as YouTube's video previews) are no longer outlined in place of what you see. The outline also shows as soon as F9 is pressed, without moving the mouse.

### Added
- **Drags snap to edges.** When you drag out a region after F9, its sides snap to a nearby edge, such as a pane's border or the edge of a picture, so the clip lines up with what's there. Hold Alt while dragging to place the sides freely.

## [0.9.11] - 2026-10-27

### Changed
- **Clicking to clip a pane works in many more apps.** After F9, KlipShot now also looks for panes in the picture itself: areas with a border or their own background, such as a sidebar, a toolbar, a list or a chat. So panes are outlined in apps that don't describe their layout to Windows, like Qt apps, games, video and remote desktops. Chrome, Edge, Firefox and apps built on them (Discord, VS Code, Slack…) are also asked to describe their pages as soon as F9 is pressed, so panes inside web pages are found sooner. Pointing at the bare desktop no longer outlines the gaps between windows.

## [0.9.10] - 2026-10-27

### Added
- **Click to clip a window or pane.** After pressing F9, the window or pane under the mouse (such as a sidebar or a dialog's panel) is outlined. Click without dragging to clip just that; drag as before to pick any region. Point at the title bar or the window's edge to take the whole window. This works inside most apps, including browsers and Office.

## [0.9.9] - 2026-10-27

### Added
- **A setup, as well as the portable zip.** Each release now also has `KlipShot-<version>-win-x64-setup.exe`. It installs KlipShot just for you, with no admin rights needed, into `%LocalAppData%\Programs\KlipShot`, and keeps your clips in that same folder. It adds KlipShot to the Start menu, and can add a desktop shortcut and start KlipShot when you sign in. Uninstalling asks whether to delete your clips too, and keeps them unless you say yes. The portable zip works as before.
- **Installed copies update with the setup.** Help → Check for updates downloads the new setup, checks it, runs it without any questions and restarts KlipShot. The downloaded setup is then deleted.
- **Import from a portable copy.** The first time an installed KlipShot starts, it offers to bring in the clips, folders, settings and backups of a portable copy. **Import from a portable copy...** in Tools → Settings → Starting up does the same at any time. The portable copy isn't changed.

## [0.9.8] - 2026-10-27

### Added
- **Pick where backups go.** **Change folder...** under Backups in Tools → Settings sends backups to any folder you choose, such as another drive or a synced folder. **Use default folder** goes back to the `Backups` folder next to `KlipShot.db`. Backups already made stay where they are, and only the newest 10 in the chosen folder are kept.

### Changed
- **Settings fits on the screen.** Tools → Settings now lists its sections on the left (Pasting, Starting up, History, Backups, Screen clips, Sounds and look, Updates) and shows one at a time on the right, instead of one long page that could run off the bottom of the screen. While KlipShot runs, it opens on the section you last looked at.

## [0.9.7] - 2026-10-27

### Added
- **Rename clips in the list.** Right-click a clip and choose **Rename...** (or select it and press F2, or use Edit → Rename). The new name is only what the list shows: the clip's text, image or files stay exactly as copied, and pasting it pastes the original. Search finds clips by their new name too. Leave the name empty to show the clip's own text again.
- **Automatic backups of your clips** (Tools → Settings, off unless you turn it on). Pick every hour, every 6 hours, every day or every week, and KlipShot saves a copy of its database, with all your clips, folders and settings, into a `Backups` folder next to `KlipShot.db` while it runs. The newest 10 copies are kept. **Back up now** makes one at any time, and **Open backups folder** shows them. The README explains how to restore one.

## [0.9.6] - 2026-10-27

### Fixed
- **Screen clips no longer zoom in on scaled displays.** On a monitor set to 125% (or any scale other than 100%), pressing F9 could make the frozen screen jump larger. The clip overlay now sizes itself from the window it's actually drawn in rather than the scale Windows reports, and puts itself back over the screen if Windows resizes it for a scale change.

## [0.9.5] - 2026-10-27

### Changed
- Nothing new to use. This release lets 0.9.4 try updating itself (Help → Check for updates).

## [0.9.4] - 2026-10-27

### Added
- **KlipShot can update itself.** When **Help → Check for updates** (or the startup notice) finds a newer version, KlipShot asks "Update now?". Nothing downloads without a yes. It then downloads the release from GitHub with a progress bar, checks it against GitHub's SHA-256 checksum and refuses anything that doesn't match, swaps `KlipShot.exe` for the new one and restarts. Your clips (`KlipShot.db`) aren't touched.
  - If KlipShot's folder isn't writable (for example under `Program Files`), it offers the download page instead, as before.
  - KlipShot isn't code-signed, so SmartScreen or antivirus may now and then be wary of a freshly downloaded exe. That's no different from downloading it by hand.
  - This version is the first with the updater, so the first update it can install by itself is the one after it. To get this version, update by hand.

## [0.9.3] - 2026-10-27

### Added
- **Check for updates when KlipShot starts** (Tools → Settings, off unless you turn it on). At most once a day, KlipShot quietly asks GitHub for the latest version, and a notice by the clock opens the download page if there is a newer one.

## [0.9.2] - 2026-10-27

### Changed
- The theme picker is gone from **Tools → Settings**. Pick themes in **View → Theme**, which stays open while you try them.

## [0.9.1] - 2026-10-26

### Changed
- **Releases have moved** to [github.com/Argusi/KlipShot-releases](https://github.com/Argusi/KlipShot-releases/releases). **Help → Check for updates** and **Help → How to use KlipShot** now look there, so update checks work again.
- **KlipShot is no longer under the GPL.** It is free to use, with all rights reserved; see `LICENSE`.

## [0.9.0] - 2026-10-26

### Added
- **Six new themes** (View → Theme): Latte (soft pastel with purple), Solarized Light (warm cream with orange), Dracula (purple and pink), Gruvbox (warm retro amber), Everforest (muted green) and Rosé Pine (deep plum with rose).

### Changed
- **New app icon**: the paperclip over a screen-capture frame, on a blue gradient tile. `KlipShot.exe` now carries the icon itself, so Explorer, Start and pinned taskbar shortcuts show it, with a separate design that stays sharp at 16 px in the tray.
- **View → Theme** stays open when you pick a theme, so you can click through them and see each one at once.

## [0.8.1] - 2026-10-26

### Added
- KlipShot is now free software under the **GNU General Public License v3**. The licence is in `LICENSE` (also in the release zip), and the About box and README say so.

### Changed
- **Help → About KlipShot** is now short: the version, who made it, the GitHub page and where your clips are stored. The how-to notes it used to have are in **Help → How to use KlipShot**.

## [0.8.0] - 2026-10-26

### Added
- **Screen clips.** Press **F9** to clip a region of the screen, or **Print Screen** to clip the whole screen. The screen freezes so menus and tooltips are kept, and the clip opens in an editor with arrow, rectangle, pen, highlighter, text, blur and crop tools, colours, line widths and undo. **Copy** saves it as an image clip; **Save** writes a PNG file. Both keys can be changed in **Tools → Settings → Screen clips**, and both captures are in the tray icon's menu.
- **Edit image** (Ctrl+E, right-click or the Edit menu) opens any image clip in the same editor. Copy saves the marked-up version as a new clip and keeps the original.

### Changed
- **Clippy is now KlipShot.** The first run takes over Clippy's clips, folders and settings, and its "start when I sign in" entry. Quit Clippy before starting KlipShot.
- **Paste as text → Without formatting** is now called **Plain text**.
- Sharper on high-DPI and mixed-DPI monitors: KlipShot now handles each monitor's scale itself.

### Fixed
- KlipShot now remembers the width of the folder list, the split between the clip list and the preview, and the width of each clip list column, not just the window's size and position.

## [0.7.0] - 2026-10-25

### Added
- **Select several clips** with Ctrl+click, Shift+click or Ctrl+A, then delete, pin or move them all at once (Del, right-click, or drag them onto a folder). Clippy asks before deleting more than one clip.
- **View → Button labels** (also in Settings) turns the names on the toolbar buttons off for an even smaller, icons-only toolbar. Point at a button to see what it does.
- **Search** box at the right of the toolbar (Ctrl+F) shows only the clips in the open folder whose text, title, file names or source app contain what you type. Esc or ✕ clears it. Down arrow moves to the results and Enter pastes the selected one. PowerPaste started during a search walks only the matching clips.

### Changed
- The Settings button is gone from the toolbar; open Settings from **Tools → Settings**.
- **Pin**, **Move to** and **Delete** are no longer on the toolbar. Right-click a clip to pin, move or delete it (also in the Edit menu, Ctrl+P to pin, Del to delete, or drag a clip onto a folder). The welcome message mentions right-click.
- Smaller toolbar: shorter button names (**Paste**, **Copy**, **Paste as**) and tighter spacing, so the whole toolbar and the search box fit on one row at the default window size. Each button's tooltip starts with its full name.

## [0.6.0] - 2026-10-23

### Added
- **Settings window** (Tools → Settings, or Settings on the toolbar) gathers every option in one place, with a line under each saying what it does. It replaces the on/off items in the Tools menu and the InBox history size submenu, and includes Start Clippy when I sign in.
- **Right-click menu on clips:** Paste into app, Copy to clipboard, Paste as text, Pin to top, Move to folder and Delete clip.
- **Move to folder** (toolbar, Edit menu and right-click) moves a clip without dragging it.
- **New folder** button under the folder list.
- A welcome note the first time the window opens, explaining how to paste a clip back.
- Hints in an empty InBox or folder, and a note above the clip list when the open folder is locked.
- The first time you start PowerPaste, Clippy explains how it works before it hides.
- **Help → How to use Clippy** opens the guide, and **Help → Keyboard shortcuts** lists the keys.

### Changed
- Clearer names: **Paste into app** and **Copy to clipboard** on the toolbar, **Paste as text** (Without formatting, Remove extra spaces, Clean up links), **Save changes** and **Undo changes** in the preview pane, **Close window (Clippy keeps running)** and **Quit Clippy (stop saving copies)** in the File menu, **Quit Clippy** in the tray menu.
- The window title shows the open folder, for example "Clippy – InBox" or "Clippy – Work".
- PowerPaste is one **PowerPaste** drop-down: Start here, then older clips, or Start here, then newer clips. **Stop PowerPaste** only appears on the toolbar while PowerPaste is on.
- The toolbar is grouped into using, organizing and PowerPaste, with Delete and Settings kept apart at the end. The Pin button reads **Unpin** on a pinned clip.
- **Save changes** and **Undo changes** only appear once you edit a text clip, and the preview header says when saving will remove formatting.
- **New folder** moved from the Tools menu to the File menu. The folder list root is now called **Folders**, and the lock options say where new copies go.
- List columns are now Clip, Copied, From app and Size. New clips record the app's own name ("Microsoft Word" instead of "WINWORD"), and older clips show it in normal case.
- In a narrow window the toolbar wraps onto a second row instead of hiding buttons. **Move to** also offers **Move to a new folder...**.

### Fixed
- Pressing Esc to close a menu no longer hides the whole window.
- The toolbar's drop-down menus (Paste as text, Move to, PowerPaste) now use the theme's colours instead of a light system look in dark themes.

## [0.5.1] - 2026-10-22

### Changed
- **Faster image copies:** images copied as PNG are saved as they are instead of being re-encoded.
- **Faster history trimming:** lowering the history size removes old clips in one step.
- The "on the clipboard" icon now sits in its own column at the left of the clip list, so titles and thumbnails stay aligned.
- The database now compacts itself at startup when more than a quarter of it is unused space, so it shrinks after the history size is lowered or large images are trimmed.

## [0.5.0] - 2026-10-22

### Added
- **Pin to top** (toolbar, Edit menu or Ctrl+P): pinned clips stay at the top of their folder or the InBox, show a pin, and are never trimmed by the history size limit.
- **Always on top** (View menu) keeps the Clippy window above other windows.
- **What's on the clipboard** is now shown: the matching clip gets a clipboard icon, and the status bar and the tray tooltip name it. It follows copies made in Clippy and in other apps.
- **Keep window open after paste** (Tools menu): Clippy comes back in front after pasting, ready for the next clip.
- **Double-click copies instead of pasting** (Tools menu): a double-click only puts the clip on the clipboard; Enter still pastes.
- **Check for updates** (Help menu) asks GitHub for the latest version and offers to open its download page. Clippy only connects when you click it.

## [0.4.0] - 2026-10-22

### Added
- **Open window at startup** (Tools menu): open the Clippy window when it starts, instead of starting hidden in the tray.

### Changed
- Clearer Help → About text, grouped by task, including the copy sounds and a link to the full guide.

## [0.3.0] - 2026-10-22

### Added
- **Copy sounds.** A short beep when a copy is saved, and a double beep when you copy the same thing twice in a row (that copy isn't saved). Turn them off with Tools → Play sounds on copy.
- **Themes** (View → Theme): Follow Windows, Fluent, Midnight, Nord and Classic. Dark themes get a dark title bar.

### Changed
- Vector icons replace the emoji glyphs, and the tray and window icon is now a paperclip.

### Fixed
- Crash when dragging a folder over the clip list.

## [0.2.0] - 2026-10-22

### Added
- **Folders** under My Clips to organize clips. Right-click My Clips (or use Tools → New folder) to create one; right-click a folder to rename, lock or delete it.
- **Locked folders.** A locked folder (🔒) never receives new copies. Copies made while it is open go to the InBox instead, the InBox turns bold, and a tray notice appears once per folder per session.
- **Return to InBox after paste** (Tools menu), so the next copy lands in the InBox.
- **Drag and drop:** reorder clips within a folder, drop clips onto a folder (or the InBox) to move them, and drag folders to reorder them.
- **Start at login** option in the tray menu.
- Single-file release build: one `Clippy.exe`, no .NET install needed.

### Changed
- New copies go into the folder you have open (unless it is locked).
- The history size limit applies only to the InBox; clips filed in folders are never trimmed.
- If the folder holding `Clippy.exe` isn't writable (for example under Program Files), the database is kept in `%LocalAppData%\Clippy` instead.
- The About box shows the real version number.

## [0.1.0]

### Added
- Clipboard history in the system tray, with an Explorer-style window.
- Keeps text, RTF, HTML, images and file lists.
- Paste into the previous app (Enter or double-click), Copy, and Paste as with text transforms.
- PowerPaste: each Ctrl+V pastes the next clip, going down or up the list.
- Edit text clips in the preview pane.
- Adjustable history size.
