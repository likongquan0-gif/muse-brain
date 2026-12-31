# Windows EXE Delivery

## Do the work end to end and verify claims about the PC

- Build and deliver the finished package yourself by default. A user who taps a teach me option often still expects the result, and a long tutorial with paste this steps is where this work stalls.

- Verify the state of the user's PC before acting on a report that something is installed, cloned or packaged. A tapped done option is not proof, so check for the expected file, folder or program and report what is actually there.

- Search the likely install locations and app folders before concluding a tool is absent, and separate a standalone install from a copy bundled inside another app. A bundled `git.exe` outside the system path does not let the user run `git` in a terminal and can vanish when its host app updates.

- Offer one short fallback command when the user truly has to act, such as a `winget install` line for a missing tool, instead of a download page walkthrough. Ask for a screenshot of the result rather than another done tap.

- Check the current device guidance for what can be written or run on the user's PC before promising a route. Terminal apps, executable files and batch files may be closed to Muse even when ordinary files can be placed, and that decides whether delivery is a file copy, a zip or a download.

## Design for repeated daily use, not for the screenshot

- Remember the last chosen folders and settings between runs, and name output files automatically from the source table or folder name plus the operation. Do not make the user retype a path or invent a filename the app can derive.

- Keep work tools restrained by default, with a simple light or beige main area and decoration confined to a slim header. A themed background the user asked for can still be rejected as overdone once seen, so keep the working surface quiet and put any strong styling where it does not sit behind the data. Save a flashy style for entertainment apps where the user asks for it by name.

- Make every node in a folder tree do what its type suggests. Folders open as folders in the file manager as well as expanding in the tree, files open as files, and the action buttons follow the current selection instead of assuming a file is selected.

- Load large folder trees lazily and scan in the background. A work folder can hold thousands of items, and expanding one level at a time down to files keeps the window responsive while search and category views cover the whole set.

- When the app keeps a work log, open it on the current day without being asked, record the user's actions in the app with timestamps and deduplication, and autosave while typing and on close. Keep the log and other user data outside the install folder, such as under the roaming app data folder, so overwriting the program with a new version never loses it.

- For a tool that processes folders of files, show every input folder path and the output location on the main screen, each with browse and open actions. Show progress as a bar with the file being processed, its position in the count, live row counts per category and a scrolling log, and preview the full output path before the run, with the next version number chosen automatically so nothing is overwritten. After the run, show where the output landed with open folder and open file actions. A summary the user cannot watch or find afterwards reads as a black box even when the numbers are right.

- Apply a correction to one screen or table as a rule for the whole app. Removing columns, centering content or lightening a style in one place usually means the same treatment everywhere it appears, and each such round is a new version.

## Verify the content inside the app actually works

- Probe every catalog entry the app ships before delivery, not a sample. Radio streams, links and media entries rot quickly, and a long list where many entries fail reads as a broken app even when the code is fine. Drop or blacklist entries that fail the probe and support the stream formats the surviving entries need, such as HLS.

- Never present a short preview as a playable song. Label previews with their length wherever they appear, put full length results first, and state the limit before delivery rather than letting the user discover it by pressing play.

- State the legal limit on full length content up front and build the full length route from sources that allow it, such as official embed players and free full tracks. Verify each embedded item exists through the provider check, such as an oEmbed lookup, and test playback from the origin the packaged app will actually run from.

- Give depth in the category the user asks more of instead of spreading the same count everywhere. A request for more of one kind of content is a catalog building task with the same probing and full length rules, not a label change.

- Test the exact action the user will take on each kind of entry. Playing, opening, searching and exporting each need one live pass in the built app, since an entry that lists correctly can still fail when opened.

## Give the project one version number that shows everywhere

- Check for an existing version before answering a version question, searching the repository root, the app pages and the manual. A repository with no version file and no release tag has only commit history, and the answer should say so with the latest commit rather than inventing a number.

- When adding versioning to an unversioned project, set a baseline such as v1.0.0 with one version file as the single source, a changelog recording what each release contains, and the version shown where the user will look for it, such as the page title and footer, the local launcher, the manual header and the executable filename. State the increment rule in the changelog, patch for fixes, minor for features and major for breaking changes, increment on every release however small, and sync every display place each time. The user checks which build is running by that number, so a silent rebuild under the same version reads as no change.

- Record the pre version commit history in the changelog when the user asks what each version added, distinguishing feature commits from documentation only commits. A baseline version that only labels existing work should say so, so nobody reads it as a feature release.

- Say plainly that a version pushed to the repository is not yet the version running on a deployed site or on the user's PC. Those copies show the new number only after their own deploy or pull step.

## Keep source under the git arrangement the user chose

- Follow the git arrangement the user chose for the project and do not re-ask it on every new tool. When the user chooses local git only, commit each version locally with the version in the message and do not push or nudge about a remote unless the user revives it.

- Verify private repository access with a read before saying a repository is reachable. OAuth success and a created repository prove nothing until the repository is selected for the app installation, and an unselected private repository looks exactly like a missing one.

- Check the live tool list and its permissions before promising to create a repository or add an automation workflow file, following the GitHub amendment linked below. State any limit first and give the user the one short manual step only when it is real.

- Treat a snapshot push as text only. Binary assets such as an icon file do not travel, so embed a small binary asset in the source in encoded form and regenerate it at build time when the repository must stay self contained.

- Keep generated binaries out of the repository with an ignore rule for the executable and build folders. A cloned project then needs a build step before it runs, and saying so up front prevents a fruitless hunt for the executable.

- Say plainly when files copied through the connector are a file copy rather than a clone. Without the git metadata folder the copy cannot pull updates, so name the rename and clone step that turns it into a real checkout, or keep syncing it yourself.

- Verify synced files on the PC against the repository commit, file by file, and report the commit the copy matches. A version question then has a concrete answer even before a real clone exists.

## Build the Windows executable from Linux

- Prefer a native Windows build route when one is verified, such as a hosted Windows runner whose workflow file already exists. Fall back to building on the Linux machine with Wine and a Windows Python when no such route is open, and label that route as a workaround proven on one small app.

- Expect the embeddable Windows Python to lack the GUI toolkit. Extract the matching toolkit and library installers into the embeddable folder, extend its path file with the library and package folders, enable site imports, and verify the GUI import before building.

- Download dependency wheels for the Windows platform on the Linux side and install them offline inside Wine, since networking inside Wine may not work. Pin the same Python version across the interpreter, toolkit and wheels.

- Copy a spec file with a non ASCII name to an ASCII build name before passing it through the Wine command line, where the name can garble. References inside the spec to the source and output names can stay as they are, and set a UTF-8 locale for the build when a non ASCII package name still errors.

- Run the built executable under Wine with a virtual display and screenshot it, launching it in a pseudo terminal. Without one, Wine can report embedded Python and handle errors that an older build shows too, which is a launch method fault rather than an app fault. Check the window renders, controls respond, resizing works and the version number shows where the app displays it, and treat missing emoji glyphs in the screenshot as a Wine font gap rather than an app fault until real Windows shows otherwise.

- Change only the layer the request touches and test the result running, not just compiling. Interface requests such as resizable windows and open folder buttons need a live check at more than one window size, since a fixed layout can squeeze the log or controls out of view.

## Package for the tool the user will open it with

- Set the UTF-8 filename flag on every zip entry with a non ASCII name, or give the packaged file an ASCII name. A zip without that flag fails in the built in Windows extractor with an invalid archive error even though it opens fine on Linux, so verify the flag, the archive integrity and the extracted file hash against the build before delivery.

- Put the version in the package filename as well as in the app, so a new zip beside an old one on the PC or in chat cannot be mistaken for the same build. Carry the version in the executable filename itself too, incrementing with each release, so the program the user double clicks names its own build after extraction. When the user asks for this from the next packaging onward and the current package can be rebuilt at once, apply it to the current package in the same turn rather than leaving an unversioned executable in place.

- Test the package the way the user will use it, not only the way it was built. The acceptance test is extraction with the built in Windows tool and a double click launch, so a verified executable inside an unopenable zip is still a failed delivery.

- Deliver a zip when an executable cannot be written to the PC directly, by the route the user chose and kept for later versions. A copy placed on the PC goes in the project folder the user named with its size confirmed and a chat copy attached as a fallback, while a chat download needs no PC copy at all. When copying to the PC times out, switch to the chat download at once instead of retrying the copy, and say plainly that the new zip overwrites the old program while user data stays put.

- Warn about the unsigned program prompt and slow first launch in the delivery message, with the exact clicks to run anyway. Both look like failures to a first time user.

- Leave the delivery open until the user confirms extraction and launch. When extraction fails before the app ever ran, fix the packaging and replace that same version package rather than asking the user to install another extractor or retry the same archive.

## Deploy through the local copy the user reviews

- Stop a publishing route the user declines and do not retry it another way. When they redirect the change to their local copy for review before any server upload, that order is the plan, and the server step waits for their approval of the local result.

- Compare the local copy against the repository or last release before writing, and back up the files about to change in a dated folder beside them. A local copy with unsynced edits must not be silently overwritten by the newer build.

- Expect the PC to refuse some file types, such as scripts, even when other files write fine. Package the refused files in a zip with their exact destination paths, and verify each one actually landed by content or hash before deploying, even when the user reports the review went fine. Deploying with an old script in place ships a button that does nothing.

- When the user has to run the upload themselves, give one script for them to run that checks the new files are in place first and stops if they are not, pulls live data back before overwriting anything, then deploys, verifies the live version and ends on a clear done or failed marker. Ask for a screenshot of that marker rather than a report that it ran.

- Ask for or inspect the user's real file before fixing an upload allowlist. A feature tested only against common formats can reject the one format the user actually holds, so include that extension and test upload, download, replace and delete with a file of that type and size. Keep fixed slot names exactly as the user gave them and flag a possible typo instead of silently correcting it.

## Simplify an admin backend and answer why before fixing

- Remove exactly the blocks the user marks and the explanatory text around them, keeping titles, buttons and status only when they ask for a concise backend. Stop the corresponding rendering code in the same change so removed blocks do not error, keep backend interfaces unchanged, and verify the retained functions still load before packaging.

- Treat a why question as a request for the cause, not as approval to build the fix. Answer the diagnosis first, present the repair as a choice, and build or deploy a patch version only after the user chooses it. A fix delivered unasked can be withdrawn, and then the staging copy, package and version number all have to be reverted to the standing release with the server confirmed untouched.

- Diagnose an unstyled page by what did load. Data and script running with only the stylesheet missing points at the stylesheet request, so check the deployed bundle actually contains the file, the server serves it with a style content type rather than a login redirect, and whether the affected browser cached a pre-login redirect response for that address. Another browser looking normal proves little, since its cache can mask a missing server file, so verify the file on the server directly.

- Offer cache busting the stylesheet and script addresses as the durable repair and clearing the browser site data as the immediate workaround, and label which is which. State the likely cause as likely until the server file and response are checked, rather than presenting a cache explanation as proven.

## Record activity locally without screenshots

- State the limit plainly when asked to watch a screen for a weekly summary, and offer the no screenshot alternative in the same message. Continuous capture needs repeated approval and collects chat, passwords and company material, while a local recorder answers the same question from metadata.

- Record only the foreground app, a cleaned file or folder title and active time, sampled at a short interval. Browser, communication, mail and password apps contribute duration only with no title, and nothing records keystrokes, clipboard, chat, mail or page content.

- Stop counting after a stated idle threshold, across lock, sleep and midnight, and merge brief switches so the totals describe work rather than window flicker. Keep the data on the PC with a stated retention, and give pause, stop, clear and export controls the user can reach.

- Default recording and autostart on only at first run, then respect the user's settings exactly. A background recorder that keeps running after the window closes needs a single instance guard and crash recovery that does not double count the open segment.

- Summarize from the exported report the user agreed to, and say so when no report exists because the recorder was never installed or started. Never invent a week of work, and distinguish recorded active time from work output, since offline time is absent and duration only apps say nothing about what was done in them.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading and pushing repository files, with its snapshot push limits.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Add a hosted Windows build workflow once, with the user's one manual commit if the connector cannot write it, so later versions package themselves and publish a downloadable zip without a Wine build each time.

- Keep a local build folder with the Wine prefix, Windows Python and offline wheels between versions. Rebuilding then skips the slowest setup and only reruns the packaging step.
