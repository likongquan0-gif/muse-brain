# Workbook Reconciliation

## Read the whole workbook before filling anything

- Read every sheet in a workbook you are filling or reconciling, including hidden and auxiliary sheets, before deciding what a number means. A summary sheet alone does not show whether its figures are entered, derived from detail sheets behind it, or carried from an earlier report.

- Trace each summary figure to the detail rows or formula that produce it, and check that the two agree before changing either. When a detail category folds into a summary column under a different name, or a summary value is back-calculated from a total minus its categories, write that mapping in the notes sheet.

- Compare a previous report against the current one figure by figure, and separate real progress from a change of scope or counting basis. A total that moved because shared items changed owner, a category was redefined, or the source date moved is not progress, and the delivery message should say which it is.

- State in the notes the source and its date for every figure you fill, and name the areas or categories the local data does not cover. Keep template values for uncovered areas, mark them unreviewed in place, and never present a kept template value as a checked one.

## Fill the template the user gave

- Put the results back into the user's own template or table, in its rows and columns, and treat any explanation sheet as an attachment to that filled table. A reconciliation note with the quantities left out of the template is not the deliverable the user asked for.

- Preserve the template structure, styling and total formulas, unless the user has chosen an optimized copy that freezes heavy formulas to values, and check what each total formula sums before splitting a row. When one total row becomes two owner rows, deduct from the original row what the new row carries so the pair still sums to the original total and nothing is counted twice.

- Leave a cell blank when there is no basis to split or fill it, and say in the notes that blank does not mean zero. Keep the unsplit full amount on the main row with a note rather than inventing a split, and do not force row sums to a total by adjusting a figure you cannot support. Name any remainder that belongs to neither owner instead of absorbing it silently.

- Show where a difference between the template and a newer source was absorbed. When one owner's figures come from the newer source and the other row is the template total minus that owner, the counting basis gap lands in the second row, and the notes sheet should say so cell by cell.

- Put a version suffix on from the first version of any file placed on the user's PC, as _v1, then _v2 and _v3 on revisions, keeping the previous version beside it. Never overwrite a delivered file under the same name, leave the user's original template untouched, and when an unversioned copy already sits there and the user says to keep both, leave both in place and version only what comes after.

## Consolidate many files into one table

- Inventory the folder completely and report the file count the inventory proves, then inspect the sheets inside a sample of files and confirm sheet names and visibility across the set before extracting. Files built from one template often carry hidden or auxiliary sheets with template residue repeated unchanged across dozens of files, and extracting every sheet inflates the result with duplicated rows.

- Take only the main sheet from each file, identified by its header fields and name, and skip hidden sheets and visible auxiliary sheets. Keep the excluded rows on a separate sheet with their source file, sheet name and visibility, so nothing is silently discarded and the exclusion can be audited.

- Keep cancelled, unsent and off-category files in the consolidation when the user asked for everything in the folder, distinguished by a source file column, rather than dropping them on your own judgement.

- Flag exact duplicate rows across files without deleting them, and report the files involved. Identical rows can be a repeated application or a copying artifact, and only the user can say which.

- Handle a workbook that fails to parse by working on a copy, for example stripping a broken autoFilter in memory, and never modify the source file to make it readable. Report which files needed that treatment and confirm their row counts came out whole.

- Order consolidated rows by the numeric sheet number in the source file name, not by filename text, so a single digit number sorts before a double digit one. Apply the same numeric order in every category of a multi category summary, including returns, since the user reads the summary in sheet number sequence.

- When one summary workbook holds several categories, give each category its own sheet plus a notes sheet, inspect each category for layout variants before extracting, and map variant layouts onto one set of unified columns, naming the mapping in the notes. Where one sheet number exists in several versions, take only the latest version and list the excluded older ones, and exclude earlier summary workbooks sitting in the source folders so the summary never summarises itself.

- Reusing an earlier summary for one category is a cutoff, not a completion. Compare its highest sheet number against the folder's current highest number and append the newer sheets before delivering, stating the cutoff the reused part carries. Delivering the reused part as current leaves the newest sheets out, and the user finds them missing.

- Regenerate the notes sheet from the final data in the same pass. A notes sheet carried forward from an earlier version can still claim a category is empty or unfinished while its rows sit in the workbook, and correcting that takes a new version even when no data cell changes.

- Reconcile the output before delivering. Per file row counts should sum to the total, the notes sheet should list every file with its count, and spot rows from the first and last files should match their sources exactly.

## Match data between tables without overwriting

- Confirm the column mapping and the match key before matching, and check the source for duplicate keys and for how many values each source column actually holds. A key that repeats in the source cannot fill a target cell unambiguously.

- Fill only empty target cells when the user sets that boundary, and never overwrite an existing value, even where the source disagrees, apart from a scoped exception the user directs for one field such as the reported date rule below. Report how many cells each column gained and how many stayed empty for want of a source value or a key match.

- Keep the original file untouched and write the matched result to a new file with a short log of what was filled. When the target headers cannot be found, ask for a screenshot of the header row instead of guessing column positions.

- Check file sizes before pulling large workbooks from the user's PC, and switch route after the first truncated transfer instead of retrying the same route while the user waits at the machine. A local tool that runs beside the files on the PC, a split file, or a chat upload each beat a second identical failure, and the smaller source file can still be fetched and verified while the large one takes the other route.

## Judge readiness from where the material actually is

- Map every source status field to a physical place before counting anything ready. Issued from a warehouse, sent to painting or held in a laydown is not arrived at the workface, and counting an issue field as on site can multiply the ready count several times over.

- Sanity check a computed ready count against any manual ready status already in the table. A large gap between the two is a counting basis question to name at the top of the delivery, with the field that causes it, and offer a strict recount that only credits arrival at site.

- State whether quantities were deducted per row. When the same material pool is matched to many rows without deducting, one delivery can make many rows look ready, and the count is an upper bound rather than a work list.

- Verify an uploaded copy before matching from it when its size differs greatly from the file on the PC. Check its title and date, data row count, key uniqueness and area coverage against the scope being judged, and state in the notes that the verdicts rest on the uploaded copy.

- Edit a very large workbook by changing the XML inside a copy when a full load would be slow or a broken filter blocks parsing. That preserves formulas, cached values and styling, and where the formulas stay live, setting recalculation on load lets dependent formulas follow the filled cells. An optimized copy built to open without recalculating is the deliberate exception below. Verify the archive opens, the sheet counts reconcile and the original file size and hash are unchanged.

- Distinguish a cached error in a formula cell from an error typed into a plain cell. A plain error cell can be filled within the boundary the user set, formula cells stay untouched even when their cached value is an error, and new verdict columns are the authority where an old formula still shows one.

## Label why work is blocked

- Use the restriction categories the user names for the final status column, and keep manual labels from the source by normalizing them into those categories. Report how many rows in each category were manually labelled and how many were inferred, so the two never blur.

- Never infer a category that needs eyes on site, such as scaffolding or crane access. Fill it from manual labels only and say so, even when that leaves the category smaller than the others.

- Derive an inferred category from the pattern inside the manual labels, such as a size and joint type range, and check the derivation against that sample before applying it. A residual category that collects everything left over, and a category guessed from joint shape alone, are weak inferences to flag for spot checking with their row counts.

- Give every row exactly one final status under a stated priority order, keep small original categories that fit none of the named reasons instead of forcing them in, and reconcile the status counts to the full row total.

## Record reported events in the working ledger

- Record reported events in the ledger the user actually works from, not in a standalone file, when they say to record it there. Add the event sheet inside that ledger, fill only empty matching date cells in its status sheet, keep the original value where a reported date conflicts and note both dates, and list entries the ledger does not contain for the user to verify rather than inventing rows. Do not write a spool level event into a joint level date column, and trace any summary count that moves because a blank was filled.

- Treat a user direction that the reported date governs as an explicit exception to fill empty only, scoped to that date field. Overwrite the old date with the reported one and keep the old date in a remark for traceability. When the user extends the direction to earlier reports, apply it retroactively to every recorded event rather than only the new batch, and audit the whole event record against the status sheet in the same pass, since that audit also surfaces entries whose status cell is still blank or uninstalled despite an event record. Correct those, move the summary counts they affect, and report how many dates were overwritten, how many already agreed, how many were repaired and how many entries the ledger still does not contain.

- Check which sheets a user's cleaned ledger still carries before assuming earlier sheets survive. A tidied copy can drop the ready list, event record and notes sheets, so name what is missing, back the file up under a dated name beside it, and restore dropped sheets only when the user asks. Recalculate a restored ready list from the newest data rather than copying the old list forward, since recorded progress expires entries on it.

## Make a slow workbook open without recalculating

- Diagnose before rebuilding. A workbook that recalculates on every open usually combines a forced full calculation on load flag, external workbook links that prompt for update, and a very large formula count dominated by whole column lookups and conditional sums. Count the formulas, list the external links and read the calculation settings from the file itself, and answer why it is slow before offering the fix.

- Offer the cheap setting beside the rebuild. Switching the spreadsheet app to manual calculation stops the wait without touching the file, while an optimized copy removes the cause. Let the user choose, since freezing formulas changes what the workbook does afterwards.

- Build the optimized copy on the latest version, cut every external link, turn off forced calculation on load, and freeze the heavy lookup and conditional sum columns to their cached values. Keep light summary and plain arithmetic formulas live so totals still update, and add a notes sheet listing exactly which columns were frozen.

- Verify against the base version cell by cell on every changed sheet, with row counts per sheet and the formula count before and after. Zero value differences is the proof that freezing changed speed and not data.

- Warn plainly that frozen columns are a snapshot. Later source changes will not flow into them, new source data needs a fresh matching version, and new rows need their derived columns filled by hand. When a later edit touches such a ledger, update any header summary cached values that the frozen formulas no longer refresh, and reconcile the moved totals.

- Check the base is current before building on it. When the original on the PC was modified after the copy in hand, say that those changes are not in the new version and ask what changed, rather than silently building on stale data.

## Place the finished file on the PC without overwriting newer work

- Treat a file delivered only in chat as not yet filed. When the PC is offline, say so, keep the chat copy as the deliverable for now, and arrange a later check that places it in its folder once the PC is back, so the user does not have to remember or re-ask.

- Before placing a backfilled file, check the destination folder for a same name file and check whether the PC copy of the base changed in the meantime, then verify the placed file size matches what was sent.

- Recheck a chat only summary against the folders before placing it later. New sheets filed after the summary was built make it a stale cutoff, and placing it then files an outdated summary under a current looking version name. Warn against placing it, name the rows it misses, and point to regenerating from the folders instead. A regenerated file can reuse the same version filename with different content, so state that the two same named files differ and which one governs.

- Remember that a chat only file is invisible to later folder and summary checks. When a later task searches the folder, also account for sheets made in chat that day and not yet filed, or the duplicate check will miss them.

## Say exactly which step is blocked when work cannot proceed

- Name the exact step that failed in the first message, in the user's terms, and say what is known and not known about why. When a result was removed before it could be read, say the reason is not visible rather than inventing one, and say plainly that it is not the user's file, data or permission, so they do not offer access that cannot help.

- Keep the scope of the refusal as narrow as the evidence. One blocked request does not make a whole class of work impossible, and claiming it does forces the user to test the boundary by rephrasing, which reads as evasion. State which related work is unaffected, such as summaries, status checks and other sheet types that already succeeded.

- Do not invite rewording, a different template or another chat as a way around the same blocked request, and do not promise the step can be done later. Offer genuinely different work the user can choose instead, and let a distinct new request they initiate be assessed on its own terms rather than pre-refused by category.

- Answer the follow-up questions directly instead of repeating the refusal. A count taken from a source table is not in any output sheet until one is made, and saying where the number came from and that no sheet holds it yet closes that loop.

## Keep the reusable tool in step with the one-off result

- When a one-off consolidation exposes a wrong counting basis in the user's own summary tool, offer to fix the tool in the same turn, and apply the same sheet selection rule there. A correct table beside a tool that still produces the inflated count leaves the error in place for the next run.

- Prove the fixed tool on the same set of files that exposed the problem, and require the same total and the same per file counts as the checked table before packaging it. Add a small synthetic case with a visible auxiliary sheet and hidden sheets to show the selection rule itself, not only the total.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build the summary and detail sheets from the same extracted rows in one pass, so the summary can never drift from the detail it claims to total.
