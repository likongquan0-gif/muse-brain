# Piping Drawing Extraction

## Confirm the scope and pilot the bulk run

- Confirm which interface types belong in the output before building anything. A request that starts with welds often expands to flange, support, threaded and underground interfaces, each with the material on both sides and the item code wherever the spool and support rules below call for one.

- Record any interface type the drawing does not contain as absent rather than leaving it silent.

- Count the drawings and interface records first when the source is a whole site or system. Report the scale and offer a pilot on one system before a full run of thousands of drawings, so format and match quality get checked on a sample the user can spot check.

- Take the latest revision from the source marking of the current version. Do not infer it from the largest revision number, since a letter suffix can make a later revision than the plain number.

- Treat a screenshot or sample table the user sends as the format specification. Follow its column order, column names and material type labels exactly, and where the sample carries values this drawing cannot supply, leave them blank and note the limit instead of inventing data. Asking for the original template file is optional and never blocks the work.

- Use the settled summary columns in order, with no piece number columns: ISO No., rev, material 1, item code 1, material type 1, material 2, item code 2, material type 2, JT No., approximate location, ownership, one blank header column, and weld status, with a green header row, filters and a frozen first row. Piece numbers belong in the detail sheet only when they help checking. Fill location, ownership and weld status only from a source the user supplied, such as their sample rows, and leave them blank on a fresh batch rather than carrying values across drawings.

- Flag any place where the sample format and the drawing disagree, such as a support model in the sample that differs from the material table. Follow the sample in the summary, list the difference in the notes, and let the user decide rather than silently overwriting either value.

- Treat a correction to one row as a new rule for the whole table. Apply it everywhere it reaches, re-audit the drawing or set for other rows of the same class, and report the extra rows changed beyond the one the user named.

## Get the data without clicking through every drawing

- Inspect how the site loads its data before simulating clicks. A search list with a display cap and no export often sits on static data files or a backend interface that returns the full index, the version list and the interface records in a few read-only requests.

- Read the page source or its script references to learn the real data file names. Do not guess file names one by one, and do not rely on the live browser to save script files or show source when it cannot do either.

- Keep bulk work read-only. Stay out of admin and data entry routes even when they share the same site, and cross-check the filtered drawing count against the index count, since a version list can hold drawings the interface index does not.

- State the sign-in route honestly before starting. A plain HTTP login form may reject secure entry, so prepare the user to take over the browser and type the password there, and do not claim the site is open until a page has actually loaded.

- Use a password the user sent in chat only for the exact site and read-only scope they explicitly approve, never forward it into a browser task, and delete any temporary credential file when the download ends. A later run needs fresh approval.

## Read the weld symbols and spool boundaries

- Use the weld symbol convention the user taught for this drawing set, and check the legend again when the set changes. A solid crossed mark is a field weld and a solid dot is a prefabrication weld.

- Treat a spool as one prefabricated assembly of straight pipe and fittings joined by prefabrication welds. When an interface side belongs to a spool, fill that side with the spool number and type SPOOL and leave its item code blank, never with a single elbow, branch outlet or pipe inside the spool.

- Draw spool boundaries at field joints, flange joints and threaded joints. Everything between two boundary joints is shop welded together as one spool, including branch outlets mounted on its pipe, and a support interface is never a boundary. Do not describe prefabrication joints as the boundary, since they sit inside the spool.

- Keep field material out of the spool composition. A piece the drawing marks as field material and field welds onto a spool pipe belongs to its field joints, not to the factory assembly, even though it touches the spool.

- Tell a field joint from a shop joint at the same branch point by its marker shape before classifying it. A hexagon number at a branch outlet is a field joint and a boundary, while a circle number beside it is the shop joint, and the two can sit on the same fitting.

- List field weld, flange, threaded, support and in-scope underground interfaces as summary rows. Prefabrication joints inside a spool are not separate summary rows, but use them to decide spool membership, and reconcile the field and prefabrication joint numbers so none is omitted or listed twice.

- Take spool numbering from the printed plate tags when a leader line reaches one run unambiguously, not from inferred numbers or numbers the user uses while describing a drawing. Route order alone does not assign an official tag. When spoken numbers disagree with the tags, keep the user's composition, flag the conflict and ask which numbering governs, then rebuild every sheet under the answer and note the superseded numbering.

- Treat the user's stated spool composition as authoritative over a leader line reading. When the user names the pieces that make up a spool, rebuild that spool and every joint side touching it from their list, and flag any place where the printed tag appears to point at a different run instead of quietly following either one.

- Leave the remaining spool tags unassigned when their leader lines cannot be matched to joints one by one. Fill those sides with the actual material and item code, mark the spool assignment as pending confirmation in the detail notes, and let the user confirm before the numbers go in. Forcing a full assignment invents spool sides the drawing does not prove.

- Separate the numbering systems before answering a question about a numbered pipe. A material number, a piece number and a spool number can all be called by the same short name, so state which one the answer uses or ask with concrete choices when the weight or boundary depends on it. Do not assert a spool boundary from a tag leader alone when the run it points at is ambiguous.

- Read an angle bracket number on the drawing face as the straight pipe material number. A loose straight pipe side carries that number in the material column with type RANDOM and the pipe item code, never in a piece number column, and a pipe inside a spool keeps its number in the detail sheet while the summary shows the spool.

- Assign straight pipe numbers only when the count of tags matches the count of pipe instances and the chain along the route verifies. When the counts disagree, mark the number pending instead of forcing an assignment.

## Parse the material table and match both sides

- Test a few sample PDFs for a text layer before choosing the method. Programmatic parsing of the bill of materials and optical character recognition differ by an order of magnitude in work.

- Locate material table columns from the header words on each drawing rather than fixed coordinates, since the table shifts between layouts. Merge wrapped description fragments by position so sizes and standards are not split.

- Flag drawings whose material table is present but empty. Their interfaces cannot match from that drawing, and the empty list belongs in the output notes. Do the same for a truncated or unreadable PDF and for an indexed drawing with no PDF at all, keeping its interface rows with the codes listed as unmatched.

- Fall back to optical character recognition when a PDF carries its text as vector outlines with no text layer. Render the material table at high resolution, validate every item code against its expected pattern, record the parse method per drawing, and cross-check recognised codes against text layer drawings where the same code, description and size corroborate each other. Check for the same description carrying different codes inside the set, then narrow the user spot check to the low confidence codes instead of the whole table.

- Match each side of each interface to a material row by type and size, and take the item code from the matched row. List ambiguous sides with their candidates instead of forcing a choice, such as one size of flange in two pressure classes with no class in the record.

- Cross-check every linked position when both drawings are in hand. Fill the continuation side with the other drawing's spool number, verify its material and item code against that drawing's material table rather than borrowing a same size row from this one, and confirm the link with the continuation notes and coordinates both drawings print. Put the comparison in a link sheet in both workbooks, and do not count the joint twice when it carries a number on only one drawing.

- Write the external drawing wording the user settled on, 「链接外部图纸」, in the material position when a linked side has no drawing available to check. Leave its item code blank, keep the continuation drawing number in the detail notes and unmatched list, and never guess the far side material from a similar row. Apply the same wording across a batch wherever the linked drawing is outside the set, and count those sides in the report.

- Mark valves and other external pieces with no row in the material table as unmatched with the reason. A code copied from the user's sample that this drawing cannot verify stays flagged as sample sourced in the unmatched list.

- Treat support interfaces on their own terms. The material table may give a generic support label instead of a code, and the recorded size may disagree with the pipe size in the line number. In the current summary format the support side carries the model in both the material and code positions and the pipe side carries PIPE with the pipe item code.

- Fill the item code in its position for every material side except spool sides, which stay blank, and support sides, which carry the model. Audit the blanks before delivering, so every other blank code is an unmatched side with a stated reason and the blank count reconciles with the unmatched list.

- Mark any attribute inferred rather than read, such as a flange pressure class taken from the material class or a valve end form taken from the connection type, in the detail notes for that side.

- Reconcile the counts before delivering. Interface totals by type should agree with the source index, per system as well as in total on a bulk run, and drawings the user already knows should reproduce their known materials and item codes exactly inside the bulk output.

- Check each spool composition against the material table before delivering. Fitting counts in the compositions should add up to the material table quantities, and the straight pipe cut lengths should add up to the pipe quantity, with any gap named in the notes instead of absorbed silently.

- Inventory a folder batch completely before extracting it. Page the listing in both directions and deduplicate when one listing truncates, ignore archive files sitting beside the drawings, and report the drawing count the inventory proves rather than the count one listing showed.

- Compare a folder batch against the cached extraction by drawing number and revision before re-extracting. Reuse interface records and material tables where both match, fetch and parse the new material table where the revision moved, and flag those drawings row by row, since rematching codes from a new material table does not prove the old interface list still holds. Report how many drawings reused, moved revision and were missing.

- Report how much of a batch carries printed spool tags. Where plate tags parse for only part of the set, number the remaining spools by boundary order, mark those numbers as inferred in the detail notes, and state the parsed share in the delivery message so nobody treats inferred numbers as official.

- Rerun the whole recent batch when the user teaches a new rule and asks for the set again. Apply the rule to every drawing, deliver the result as a new version beside the previous table rather than overwriting it, and report what the rule changed in counts, such as spools formed, external link sides and links checked inside the set.

## Deliver a checkable spreadsheet

- Deliver the summary in the settled format, the interface list with the material, item code and match note for both sides, a spool composition sheet listing the pieces inside each boundary, a material table summary, an unmatched list with a reason for every unmatched side, and a notes sheet covering source, revision rule, match rate and limits. Add a link comparison sheet when linked drawings were checked against each other. When status matching ran, add the constructible, awaiting confirmation and blocked sheets plus any duplicate detail sheets to the same workbook.

- Report the match rate per side and the main unmatched reasons in the message, with the counts behind them. A single percentage hides whether the gap is empty tables, continuation drawings or ambiguity.

- Ask the user to spot check the format and any inferred numbering before scaling the same method to the full set.

- Keep the scripts and parsed caches from a bulk run so a rule change reruns from cache. Reuse verified single drawing results inside the bulk output, and tell the user a re-run needs no fresh download when that is true.

- Keep the project under git when the user asks for it, tracking scripts, the readme and the ignore file only. Leave drawing PDFs, interface data, caches, generated spreadsheets and any credential file out of the repository, since they are large, regenerable or sensitive, and commit after each rule change or re-run with new source data, naming the data version and how the results moved in the commit message. Do that in the same turn as the delivery rather than reporting the table done with the commit and push still outstanding.

- Label any workbench or space built on the extraction with its source snapshot date. It does not update itself when the source site or status files change, and new status columns belong there only when the user asks for them rather than as a silent addition.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for the source spreadsheet behind a drawing site when its footer or metadata names one. Interface records from the source file remove the scraping step and leave only the material table matching.

## References

- `~/workspace/custom-skills/piping_drawing_extraction/references/secondary-work.md` holds piece numbering, spool weighing, constructible joint matching, welding database reconciliation, daily work reporting, application duplicate checks and flange bolt torque tables. Open it with `muse.read` whenever the task touches any of those, before building the output.

- `~/workspace/custom-skills/piping_drawing_extraction/references/application-and-status.md` holds making support, spool and straight pipe application sheets, reporting one drawing's material status, dividing remaining work by unit, auditing drawing supports with no database joint, checking an uploaded support list against yard material, checking named fittings, and return checks. Open it with `muse.read` whenever the task touches any of those, before building the output.
