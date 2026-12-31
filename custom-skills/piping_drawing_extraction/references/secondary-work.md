# Piping Drawing Extraction: Secondary Work

## Number the pieces when asked

- Confirm what a newly requested piece number means before rebuilding the table, with concrete choices. The same short instruction can mean numbering pieces within a drawing or grouping by a number already in the drawing number.

- Give the same physical piece the same number at every interface it touches, in a drawing number plus sequence form. A spool number goes in the material column, and any other piece number stays in the detail sheet.

- Mark a piece that cannot be assigned from the data as pending instead of guessing.

- Respect port counts while chaining pieces together, so a tee joins at most three interfaces and an elbow or flange at most two. When the chain is uncertain, start a new number rather than merging two pieces into one.

## Weigh a spool from its pieces

- Build the weight piece by piece from the confirmed composition, listing each straight pipe, fitting and cap with its own figure before the total. A single total with no breakdown cannot be checked against the drawing.

- Weigh straight pipe from its cut length on the drawing and a per metre weight derived from the outside diameter and wall thickness in the material table. State the per metre figure so the user can reuse it for lifting estimates on the same pipe.

- Mark fitting weights as estimates when they come from standard fitting dimensions rather than a stated weight, and keep them separate from the pipe weight, which follows the cut lengths closely. Round the total up to a plain lifting figure and name the expected error on the estimated part.

- Say what a total excludes. A weight for the straight pipe in a whole drawing is not a spool weight, and a spool weight without its fittings understates the lift.

- State which composition was weighed when it could be read two ways, since the other reading gives a different lift. Give a branch pipe of a different size its own per metre figure so it is not lifted at the main line weight.

## Match spool status to find constructible joints

- Ask what each status value means before classifying, and record the user's definition in the output notes. The user defined a Finish date on a spool as usable material on 2026-12-23, and that definition came from the user rather than the file.

- Classify a joint as constructible only when both sides are spools, both are finished and the joint is not already welded. Keep support interfaces out of the constructible count unless the user asks for them.

- Put a joint with one finished spool side and a non-spool other side, or with no spool side at all, in its own awaiting confirmation class. Valves, loose fittings, random pipe and continuation drawing spools are absent from a spool status file for structural reasons, so absence does not prove the material is missing.

- Put any joint with an unfinished spool side in a blocked class and list the unfinished spools behind it, so the count can be traced to the spools holding work up.

- Carry the material, item code, spool number, finish date and any issue or release reference for both sides into each class sheet. Report the constructible count split by weld, flange and threaded joints rather than as one total.

- State which checks the classification did not make. A finish date alone says nothing about nondestructive examination, paint or release status, so name those gaps and attach the references that let the user check them.

- Warn that matching by spool number inherits the numbering quality. When spool numbers were inferred from interface chains rather than read from tags, say so and ask for a spot check of a few drawings before construction relies on the list.

## Reconcile against a newer welding database

- Compare a fresh system database against the extraction snapshot before reclassifying. Count newly welded joints, added joints and deleted joints, and keep the previous version of the table unchanged beside the new one.

- Leave database joints that the extraction does not contain unclassified in a pending extraction class. Their spool sides are unknown until those drawings are extracted, and guessing a side invents constructible work.

- Flag drawings whose database revision is higher than the extracted revision, and mark the constructible joints sitting on them. A revision rise can change materials, so those joints need confirmation before construction even when both spools are finished.

- Add the database revision, work unit and change against the previous snapshot as columns, so newly welded and newly added joints can be filtered instead of hunted.

- Separate shop prefabrication joints from field joints before comparing a fresh database with the last one. A new export can add tens of thousands of shop joints at once, and counting them as new field work inflates every total and breaks the constructible match.

- List spools whose finished status was cancelled or withdrawn in the new status file, and joints on a ready list that the new database already shows welded. A ready list built on the older snapshot expires as welding is recorded, so name how many of its joints are already done instead of presenting it as current.

- Respect a scope boundary on the working ledger exactly. When the user says not to update the ledger, or to produce only a separate table such as the material on both sides of each weld, leave the ledger untouched and put the new data only in that table, keeping spool numbers on spool sides. Offer the ledger update as a choice rather than folding it in.

## Report daily work per person

- Build a daily work report per person from the ledger dates that mean the work, fitters by fit-up date and welders by welding completion date, with joints, inch diameter and the drawing and joint detail behind each person day. Report joints with no fitter or welder filled as their own unfilled totals, since a report that silently drops them understates the work and hides the recording gap.

## Check material applications for duplicates

- Inspect how an application compilation was assembled before calling rows duplicates. A file built by merging whole application workbooks carries the same row forward into every later file, so repeated rows are usually a merging artifact rather than repeated applications.

- Drop blank template rows with no classification before counting, and report how many were dropped. Template rows inflate both the row count and the duplicate count.

- Deduplicate on row content with source file and row number excluded, then report distinct spools and distinct drawing plus item code pairs beside the raw row counts. Judge true repeat applications from the deduplicated rows and their applied and issued quantities.

- Match spool applications by spool number and material applications by drawing number plus item code, and add the result as columns on the joint table with applied and issued quantity totals. Keep separate duplicate detail sheets for spool rows and material rows.

- State the coverage of the application files in drawings reached, and warn that no match does not mean material is absent. Application files usually cover only the area the user applied for, so most constructible joints can legitimately show no record.

## Build flange bolt torque tables from the procedure

- Read the governing chapter in the body of the procedure before its attachments, and separate its tables by bolt material, target stress, coating and lubricant. A reference table from the underlying standard, a project conversion table and a calculation table in an attachment can all sit in one document, and only the tables the body specifies govern site work.

- When the full procedure arrives after work from a single page, lead the delivery with the correction if the governing tables differ from that page. Name which earlier tables or cards are superseded for construction, keep the old values only as a labelled comparison column, and rebuild the table on the governing tables rather than leaving both bases live.

- Give the pipefitter a selection order instead of a pile of tables. Gasket type first, since an isolating gasket can carry its own much lower table, then bolt material, then coating, then bolt diameter rather than flange size. Where two tables still conflict, the value on the QA torque record governs and the fitter does not choose between them.

- Search the whole procedure before pending a bolt material as uncovered. Stainless and low temperature grades often sit in their own attachments with a diameter limit, and a near grade is not the same grade, so a table for one class does not cover its strain hardened variant.

- Never substitute one bolt material table for another, and never borrow a stronger material value for a weaker grade. Fill the joints the procedure covers, put the rest on a pending list by material, and label any torque calculated from a yield strength fraction as a calculated value pending QA, with the yield and target stress shown.

- Take the bolt diameter, material and count for a flange joint from the drawing material table, and cross-check diameter and count against the flange standard for that size and class. Agreement between the material table and the standard is the confidence check, and a drawing with several bolt sizes needs the joint matched to its own size rather than the first bolt row.

- Treat a bolt as coated only when its description says so, with words such as coated, galvanized or a named coating system. Absence of coating words means uncoated even when the pipe and flanges on the same drawing are galvanized, and comparing the same item code description across many drawings confirms whether a coating variant carries its own code.

- Keep one torque column per lubricant and coating state while the site lubricant is undecided, and state that the columns must not be mixed. Narrow a site card to the single confirmed column only after the user confirms what the site actually uses, and leave reference values off a site card so nobody reads the wrong column under pressure.

- Treat a lubricant correction factor as unresolved when the procedure lists the factor without saying whether it multiplies the governing table. Ask QA that one question with the table conflict, and do not apply or drop the factor silently in the meantime.

- Extract the installation rules from the same procedure for the site card, covering face and gasket checks, alignment tolerance, hand tight and pass sequence with its percentages, tool choice by bolt diameter, calibration age and what to do on a test leak. Take each value from the procedure in hand rather than assuming a common practice figure, label any assumed percentage split for confirmation, and check whether a non metallic gasket or low class flange carries a torque cap that overrides the bolt stress table.

- State the snapshot behind an all flange joints table, with the joint count by area and how many joints have a filled torque against how many wait on the pending list. When reporting the largest torque, separate the largest filled value from larger bolts still pending and from the procedure table maximum, which may exceed anything on the project.
