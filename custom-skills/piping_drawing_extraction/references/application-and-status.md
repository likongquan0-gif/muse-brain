# Piping Drawing Extraction: Application Sheets and Drawing Status

## Make material application sheets without duplicating an earlier one

- Start from the user's own sheet when they have made one, and treat it as the authority over any version built earlier. Rows they deleted stay deleted, values they entered stay as entered, and the new version fills blanks and adds a notes sheet rather than restoring the earlier row set.

- Confirm header values that came from someone else's example before copying them. A team or department name on a shared example belongs to that sender, so ask what the user's own sheet should carry and record the answer, while fields such as department that the user confirms stay fixed.

- Follow the numbering rule of the form in hand. Where the warehouse assigns the number, leave it blank and never reuse the template's old number. Where the user's sheets run in sequence, check the destination folder for its current highest number before announcing the next number in chat, because the user may have renumbered their own sheet there since the last summary and chat memory lags the folder. Before writing, confirm no file already carries that number, and after writing verify the file landed in the folder. When the PC is offline, deliver in chat, say it is not filed yet, and arrange the backfill, since a chat only sheet is invisible to later duplicate checks.

- Search the yard support ledger main sheet by exact drawing number, never by prefix or fuzzy match, and take location, unique id, area, support tag, joint number, quantity, remark and received date from that row. Auxiliary sheets in the same workbook may have no drawing column at all, so they cannot answer a by drawing query and serve only their own stock purpose.

- Read the status fields before putting a support on a sheet. A request date, shift to field date, team or issue number means already applied for or issued, a return number needs its own note, and a blank received date means not yet arrived. Exclude issued items by default when selecting what to apply for, and flag items applied for earlier but never claimed, items already sitting on an unsent sheet, and items with no location, since each is a duplicate or findability risk the user decides on. A batch list the user hands over is the exception covered below.

- Treat the location column as part status. Values meaning already on site, not received, newly arrived and not counted, returned or location uncertain are states rather than places, so parse them out before counting yard stock or filling a position column.

- Deduplicate the user's drawing list before querying, and report drawings with no ledger rows by name instead of guessing supports for them. Cross-check the ledger row count against the support and attachment joint count for the drawing in the welding database, and against the summary of earlier application sheets, and stop to reconcile when the counts disagree. Flag a drawing whose revision has moved since the ledger snapshot.

- Collapse a repeated unique id to one row on the sheet, preferring the arrived row with a real location over a not received duplicate, and note the duplicate. Applying for the same id twice because the ledger lists it twice is the error this prevents.

- On an unclaimed supports sheet, count supports issued to another team as claimed, and keep supports applied for before but never issued on the sheet with a warehouse confirmation flag rather than dropping them. A remark that the location is uncertain or that the physical piece is a different support type than the ledger tag explains why it was never claimed, so carry that remark onto the sheet instead of presenting the row as clean stock.

- For a support sheet, fill the settled template columns in order, serial number, category, use area, drawing number, support tag as the material number, unique id, joint number, the reference field the ledger does not carry left blank, yard location as position, quantity, and the remark such as bolts included or not. Leave every field the ledger does not supply blank rather than inventing it.

- Edit the workbook XML inside a copy instead of loading and resaving the whole file when the template carries a logo image, form controls, signature block and print area. Clear old data values while keeping borders and styling, and when the row count outgrows one template page, extend the rows and move the signature block and print area down with them. Reopen the result and verify old drawing numbers and ids are gone, the row count matches the selection, and the file opens cleanly.

- For a spool sheet, check each spool against arrival records and the status file for identity code, paint system and location, and flag spools applied for before, spools already marked installed, and a spool noted as prefabricated together with another that is also being applied for separately. Missing identity codes and locations stay blank and are listed, since the source records not holding them is itself the finding.

- Check the latest revision in the drawing source the user designates before concluding anything is unapplied, and treat a revision mismatch between the status file and the drawing copy in hand as a trigger to fetch that revision rather than a footnote. A revision can leave material totals unchanged while moving pipe and branch outlets from shop to field quantity, which creates field material that was never applied for. Compare the shop and field split and the fitting locations between revisions, not only the totals, and lead the revised answer with what the new revision changed. The same check applies when explaining an uploaded drawing, where an older revision in hand needs a plain warning that construction and applications follow the latest one.

- For straight pipe and fittings, split the drawing material table into shop and field material first, because shop material already travels inside an applied spool. Check earlier applications and the material database for applied and issued quantities. Shortfall only and full material table quantity are different application bases, so when the user has not named one, present the shortfall calculation beside the full quantity and let them choose. When they choose full, flag the overlap with earlier applications plainly instead of insisting on the shortfall. Keep supports off a pipe and fittings sheet when the scope is only pipe and fittings.

- Treat the quantity basis as a per sheet choice that does not carry over. The same user can direct full quantity on one sheet and shortfall only on the next, so follow the basis named for the sheet in hand and ask only when none is named. On a shortfall sheet, exclude shop quantity already inside an applied spool, deduct earlier field applications, and when the shortfall works out to zero, do not add the row. Report the arithmetic and offer reapplying as a choice, in case the earlier quantity was never actually received, and keep the sheet unchanged when the user declines.

- When merging rows from earlier sheets onto one new sheet, take only each file's main application sheet and leave auxiliary sheets behind. Watch the quantity unit, since an earlier sheet can carry millimetres in a metres column, which a remark such as pieces times length exposes. Convert to the sheet unit, state the conversion, fill a missing size in the description from the item code through the drawing material table, and flag rows from different areas sharing one sheet in case the warehouse wants them split.

- Distinguish a batch list from a check first request. When the user hands over a list and says to apply in batch, fill every item in their order and delete nothing, even items already issued, applied for before or marked installed. Annotate each such item on a notes sheet with its earlier sheet number, issue slip and installed date, count the blank identity codes and locations, and leave the submit decision to the user. When the user instead asks to check whether items were applied for and to make a sheet only if they were not, an item already applied for gets no new sheet, and that check must also cover sheets made earlier the same day in another chat that the summary and folder do not show yet.

- Read a handwritten or photographed list back against the status file before using it. Confirm every identifier exists there, and flag any entry with a correction mark or an ambiguous digit by name, stating the reading chosen, so a misread spool number is caught before it reaches a sheet. Handwriting can omit the system letters inside a spool number, so rebuild the full number and verify it exists before using it. When the user says to put photographed items on the same sheet as an earlier one, merge them into that sheet number as a new version in the user's order instead of opening a new number, keep the earlier version beside it, and check the added items for issue to another receiver, since already issued items on a fresh application risk a duplicate claim.

- Deliver with the count on the sheet, how many were excluded as already issued or, on a batch sheet, how many already issued items were kept and annotated, which fields are blank for want of source data, the ledger snapshot date, and every duplicate risk found. A sheet that looks complete while hiding an earlier application is worse than one that arrives with warnings.

## Report one drawing's material status

- Answer whether the drawing can be built yet, then the evidence. Check shop and field joints and their welding state, each spool's finish, booking and issue state, earlier applications for spools and loose field material, supports in the yard against supports claimed, and returns. Close with the missing pieces in the order they block work, and offer to make the application sheets rather than assuming them.

- Find the actual spools through the shop joints in the welding database, not only through extracted spool numbers. Inferred extraction numbers may not exist in the status file, and a drawing's spools can hang under a sister sheet number of the same line, so an exact drawing number search alone misses both the spools and their earlier applications.

- Never treat issued as cleared to install. A spool can carry an issue slip while its status record still shows a drawing hold, and a finished spool can still be unpainted and not ready for booking. Report hold, paint and ready state beside finish and issue, since each blocks a different next step.

- Reconcile the support count three ways before reporting. The drawing material table, the support joints in the welding database and the yard ledger rows can each list a different set, and extra material table supports with no joint or ledger row need the drawing checked before anyone applies for them.

- When the user uploads a newer snapshot right after a status answer, lead with the correction to the earlier conclusion and reissue the table as a new version. Report what changed on the line asked about, then the wider movement such as newly issued spools, newly accepted field joints and any finish status cancelled in the new file, naming the affected spool.

## Divide remaining work by unit on the basis the user names

- Take the unit division from the source the user designates for each kind of work, and do not substitute a nearby column. Spool division can live in a unit column of the spool status sheet while support division lives in the unit column at the end of the welding database export, counting support form joints in all their forms such as Support, Attach and Others. A yard ledger ownership or shared column answers whose stock a piece is, not whose work it is, so using it for division misstates both units and leaves a shared bucket the user never asked for.

- Build a remaining list from the division source first, then explain shortage from the stock sources. Remaining spools are the unit's spools not yet installed, with finish, arrival, issue, application and paint state naming where each one is stuck. Remaining supports are the unit's support joints not yet accepted or completed, with yard status naming the reason, such as in the yard unclaimed and ready to apply for, no yard record, not arrived, already issued to another unit, previously applied for but never claimed, or location uncertain. Where several yard rows match one joint and no unique id can be proved, mark it pending confirmation instead of assigning one.

- When the user corrects the division basis, redo the list as a new version, keep the superseded version beside it, state plainly that its division is void, and explain the movement between versions, such as how the former shared bucket split between the two units. A corrected total with no bridge back to the old one reads as a new error.

## Audit supports on the drawing with no joint in the database

- Check a drawing support three ways before calling it missing. A support can sit in the material table with a leader on the drawing face yet carry no support tag number and no support joint in the welding database, while the yard ledger shows it already applied for and issued to site. That is a record gap that does not block construction, and the delivery should say so, including remark limits such as bolts not included that still need pairing on site.

- Scale the same audit by class so certainty is visible. Separate drawings with no support joint at all, where every material table support is unmatched, from drawings where other supports have joints but one model has none, and from plain quantity differences, since the middle class is often loose or field made pieces and is less certain. Split the result by unit from the yard ledger ownership where the database has no joint to carry a unit, keep an undivided group for supports with no yard record, and report yard state per group, especially arrived and unclaimed supports that can be applied for.

- State the audit limits as a lower bound when they apply. Name the drawing snapshot date, how many material tables could not be parsed and were left out, and whether the latest revision folder was checked, since each one can only add gaps the audit did not see.

## Check an uploaded support list against yard material

- Validate the uploaded list before matching it. Reconcile its rows against the welding database by drawing, joint number and support form, and flag a duplicated joint carrying two different models, since the list then holds one row too many and matching it as given double counts stock.

- Pair yard rows to list rows by drawing and model quantity, preferring a joint number match where the ledger carries one, and report the states separately, arrived and unclaimed, already issued and to whom, applied for but unclaimed, not arrived, returned, and no yard record or insufficient quantity. Inside the unclaimed group, separate supports applied for before from those never applied for, since only the second group is clean to apply for. A no record group concentrated in a few models often means field made or loose supports, so present that as the likely reading rather than proof the material does not exist.

- List model disagreements as their own anomaly sheet, both list model against database model and ledger joint number matching with a different model, and warn that pairings made without a joint number are quantity matches whose unique id and location need rechecking before an application sheet is built from them.

## Check named fittings against the material table and issue state

- Answer a flange, valve and bolt check from the latest material table first. No row for a named item means there is nothing to apply for on that drawing, and saying so plainly per item beats a silent omission. For items that do appear, check earlier applications by drawing and item code and the material database issue state per drawing, so applied and issued, applied and still open with no issue quantity, and never applied stay three different answers.

- Flag an adjacent item that is applied for but still open, such as a gasket beside issued valves, as its own receipt question. Folding it into the issued items hides the one piece that may still be missing, and reapplying the whole set duplicates what already arrived.

## Check material returns before netting anything

- Search the returns folder the user names separately from application sheets, and never mix the two sets when counting what was applied for. A return sheet answers whether material went back, an application sheet answers whether it was requested.

- Match the full drawing number including its area prefix. The same drawing number under a different area is a different drawing, and its returns do not belong in the answer.

- Distinguish a return row from a summary that references it. A compilation listing the same returned pieces is a reference, not a second return, and counting both doubles the returned quantity.

- Report what was returned by item code, quantity and date, and leave netting it against a new application to the user. Whether a full quantity application should deduct a returned length is their basis decision, so flag the amount and ask rather than adjusting the sheet silently.
