# Legal Digital Twins — prediction record, October 2026 sitting

Nine digital twins of the sitting Justices of the US Supreme Court, each conditioned only on that Justice's own
authored and joined opinions (October Terms 1991–2024), predicted the four cases argued 5–7 October 2026. The
predictions were filed on FantasySCOTUS on 4 October 2026, before argument, and are recorded here with the inputs the
twins saw and the hashes of everything else, so the record can be checked now and the rest verified when it is released.

Project: Raymond Duch (Nuffield College, Oxford) and Laurenz Günther (Toulouse School of Economics), Talking to Machines
initiative. Method essay: talkingtomachines.substack.com. Project page: talkingtomachines.org/projects.

## What is here

| File | What it is |
|---|---|
| `predictions_2026-10-04.csv` | 36 rows: each twin's vote, probability that the petitioner prevails, expected disposition, and the FantasySCOTUS entry filed (Alito in 25-170 recorded but not filed — recused on the site) |
| `outcomes_2026-10-04.csv` | Per case: the twins' outcome and split, the outcome as filed, and the FantasySCOTUS crowd at the moment of filing |
| `packets/` | The four one-page case descriptions the twins were given, byte-identical to the files hashed in the run log. Built on 30 September 2026 from the Court's Questions Presented, the decision below as described in the briefs, and the Summary of Argument sections of the merits briefs. The header's draft-stage "checker" field is left as it was; the Johnson packet was reviewed in the prompt sign-off of 3 October |
| `SCORING_RULE.md` | How the record will be scored, fixed in advance |
| `sealed/RUN_RECORD.json` | Run identity: model as requested and as returned, settings, index and template identifiers, packet hashes, hashes of the run log and provider results file, filing details, and what will be released on decision |
| `sealed/SEALED_HASHES.csv` | Per Justice per case: SHA-256 of the full prompt, the retrieved passage set, the evidence and context blocks, and the model's response, plus the provider's message id |
| `VERIFY.md` | How to check all of the above |
| `SHA256SUMS` | Hashes of every file in this folder |

## How a prediction is made

For each case the twin receives (i) the case packet, (ii) eight passages retrieved from that Justice's own prior
writing by three queries built from the packet — the question presented, the doctrinal area and precedents, and the two
sides' first arguments — subject to quotas (at least two passages from majority opinions and two from separate writings,
at most two from any one prior case), (iii) one-paragraph context for each prior case the passages come from, consisting
of the Reporter's syllabus (labelled as such) and the recorded vote, and (iv) the Justice's Martin–Quinn score for
October Term 2024. It returns a vote, a probability, an expected disposition, three considerations, a rationale naming
the passages it relied on, and self-assessed confidence and speculation.

Nothing from October Term 2025 or later is in the evidence; the case under prediction is excluded from retrieval by
identifier and by title; the packet is read by a person for anything that reveals an outcome before it is used. Model:
`claude-opus-5-5` (Anthropic), the identifier returned by the API on all 36 responses; adaptive thinking at medium effort,
4,000 output tokens including thinking, temperature at the API default; Messages Batch API. Run
`20261003T123540Z_october_opus55_codex`, executed by Laurenz Günther on 3 October 2026, 12:43–12:46 UTC.

## Validation, and why it is not a forecast

On the 58 argued cases of October Term 2025, with the decisions held out as the answer key, the same twins (on the
preceding index version and harness) matched 448 of 512 scorable individual votes (87.5%) and 52 of 57 outcomes;
Brier score 0.112. Those decisions were handed down between November 2025 and June 2026 and may fall inside the
model's training window; an independent screen of the 522 responses found one suggestive sign of recalled opinion
wording and no explicit admissions. We therefore report the figure as recovery of known outcomes, not as forecasting
skill. The cases in this record are the test.

## What is not here, and when it will be

The corpus, index, retrieval code, prompt template and harness are not published. The per-Justice prompts, retrieved
passages and full responses are sealed by hash and will be published case by case as the Court decides. The filing
screenshots are released with them.

## Filing

Entered on FantasySCOTUS by Raymond Duch on 4 October 2026 between approximately 08:35 and 09:05 UTC, one case at a
time, each saved once and not edited after. FantasySCOTUS listed Justice Alito as recused in 25-170, so that case was
filed with eight entries (Affirm 5–3); the nine-twin outcome was also Affirm.

## Batch 2 — run on 11 October, not filed, published after argument, unscored

Beaird v. United States (25-5343, argued 13 October) and Salazar v. Paramount Global (25-459, argued 14 October) were
run on 11 October 2026 (Salazar 03:10–03:15 UTC, Beaird 05:23–05:32 UTC; runs `20261011T031028Z_salazar_opus55_codex`
and `20261011T052308Z_beaird_opus55_codex`, executed by Laurenz Günther, same model, settings, index and template as
batch 1). **They were not filed on FantasySCOTUS before argument**: the filing step scheduled for Sunday 11 October was
not carried out, and the omission was found on 21 October. Under rule 1 of `SCORING_RULE.md` an unfiled sitting is not
scored. The runs are published here on 21 October 2026 for transparency, with the time-stamps and hashes they carry in
the run folders, as `*_2026-10-11.*`; they have no pre-argument public time-stamp and **do not enter the scored record**.
The twins' predictions were Beaird: vacate (petitioner) 9–0; Salazar: reverse (petitioner) 7–2. The Beaird packet
defines the sides by disposition because the United States, the nominal respondent, supports vacatur (see the packet's
Procedural posture). Files: `predictions_2026-10-11.csv`, `outcomes_2026-10-11.csv`, `packets/OT2026_25-5343_Beaird.md`,
`packets/OT2026_25-459_Salazar.md`, `sealed/RUN_RECORD_2026-10-11.json`, `sealed/SEALED_HASHES_2026-10-11.csv`,
`NOTE_2026-10-21_batch2.md`.

(The November sitting's first batch was filed on 31 October 2026; see the next section.)

## Batch 3 — November sitting, filed 31 October 2026 before argument (scored)

Maxwell v. Dinis (25-5930, argued 2 November), Younge v. Fulton Judicial Circuit District Attorney's Office (25-352,
argued 2 November), St. Mary Catholic Parish v. Roy (25-581, argued 3 November) and Guerrero v. Johnson (25-1003, argued
4 November) were run on 30 October 2026 (18:24–18:32 UTC; runs `20261030T182415Z_maxwell_opus55_claude`,
`20261030T182506Z_younge_opus55_claude`, `20261030T182550Z_stmary_opus55_claude`, `20261030T182626Z_guerrero_opus55_claude`,
executed by Laurenz Günther; same model, settings, index and template as batch 1; 36 of 36 responses valid, model identity
consistent) and **filed on FantasySCOTUS by Raymond Duch on 31 October 2026, approximately 05:13–05:17 UTC**, one case at a
time, each saved once and verified by reload, two days before the first argument. No Justice was listed as recused.
Twins and filed entries: Maxwell Reverse 7–2 (Thomas and Alito affirm); Younge Reverse 9–0; St. Mary Reverse 6–3; Guerrero
Reverse 6–3 (Sotomayor, Kagan and Jackson affirm in both). The crowd at filing, read immediately after our entries were
saved and therefore including them: Reverse 8–1, 6–3, 6–3 and 5–4 respectively (`crowd_justices_2026-10-31.csv` has the
per-Justice figures). Files: `predictions_2026-10-31.csv`, `outcomes_2026-10-31.csv`, `crowd_justices_2026-10-31.csv`,
`packets/OT2026_25-5930_Maxwell.md`, `packets/OT2026_25-352_Younge.md`, `packets/OT2026_25-581_StMary.md`,
`packets/OT2026_25-1003_Guerrero.md`, `sealed/RUN_RECORD_2026-10-31.json`, `sealed/SEALED_HASHES_2026-10-31.csv`,
`filing_screenshots/2026-10-31_batch3/`.

Two alignment notes. In Maxwell the United States, the nominal respondent, supports vacatur and the Court appointed an
amicus to defend the judgment; the packet defines petitioner = reverse/vacate and respondent = affirm (as in Beaird). In
Guerrero the State is the petitioner, so a vote for the petitioner is a vote for the State against the capital prisoner.

Two retrieval notes, recorded here because they bear on what the twins were shown and will be visible when the sealed
material is released; neither changes an entry. (1) The harness builds its first retrieval query from the first paragraph
under the packet's question-presented heading. In Maxwell that paragraph was the one-line grant-limitation preamble
rather than the question, so the first of the three queries carried no legal content; the second (doctrinal area and
precedents) and third (the parties' first arguments) were unaffected, and every twin read the full packet including the
question. The same occurred in Beaird (batch 2). From batch 4 the question is the first paragraph of that section.
(2) The harness excludes from retrieval any prior writing whose case title shares a word with the target title; for
St. Mary the word was "Catholic", so prior writings in Catholic Charities Bureau v. Wisconsin (2025) and any other
"Catholic"-titled case were not retrievable for that case. Builder item: exclude by identifier and full title.

(Batch 4 was filed on 7 November 2026; see the next section.)

## Batch 4 — November sitting, filed 7 November 2026 before argument (scored)

Nielsen v. Watanabe (25-417, argued 9 November), Hoffmann v. WBI Energy Transmission, Inc. (25-159, argued 9 November)
and Department of Labor v. Sun Valley Orchards, LLC (25-966, argued 10 November) were run on 5 November 2026 (16:48–16:55
UTC; runs `20261105T164847Z_nielsen_opus55_claude`, `20261105T164933Z_hoffmann_opus55_claude`,
`20261105T164959Z_sunvalley_opus55_claude`, executed by Laurenz Günther; same model, settings, index and template as
batch 1; 27 of 27 responses valid, model identity consistent) and **filed on FantasySCOTUS by Raymond Duch on 7 November
2026, approximately 17:40–17:44 UTC**, one case at a time, each saved once and verified by reload, two days before the
first argument. No Justice was listed as recused. Twins and filed entries: Nielsen Reverse 6–3 (Sotomayor, Kagan and
Jackson affirm); Hoffmann Reverse 6–3 (Roberts, Kavanaugh and Barrett affirm; the least certain case so far, every
probability between 0.40 and 0.68); Sun Valley Reverse 5–4 for the Department (Thomas, Alito, Gorsuch and Barrett
affirm). The crowd at filing, read immediately after our entries were saved and therefore including them: Nielsen
Reverse 6–3, **Hoffmann Affirm 5–4** and **Sun Valley Affirm 6–3** — the first two cases on which the twins and the
crowd disagree on the outcome (`crowd_justices_2026-11-07.csv` has the per-Justice figures). Files:
`predictions_2026-11-07.csv`, `outcomes_2026-11-07.csv`, `crowd_justices_2026-11-07.csv`, `packets/OT2026_25-417_Nielsen.md`,
`packets/OT2026_25-159_Hoffmann.md`, `packets/OT2026_25-966_SunValley.md`, `sealed/RUN_RECORD_2026-11-07.json`,
`sealed/SEALED_HASHES_2026-11-07.csv`, `filing_screenshots/2026-11-07_batch4/`.

Alignment is conventional in all three (each petitioner lost below). In Sun Valley the Department of Labor is the
petitioner, so a petitioner vote is a vote for the Department and for agency adjudication. The United States is amicus
for petitioner in Nielsen and for respondent in Hoffmann. Hold-out rule: the respondent's brief in Sun Valley relies on
a decision of this Court from October Term 2025; the packet neither names nor describes it.

Retrieval notes, recorded here because they bear on what the twins were shown. (1) In Nielsen and Hoffmann the
question itself is the first paragraph of the packet's question-presented section, as the convention adopted after
batch 3 requires, and the harness's first query is the question. In Sun Valley the packet's author placed the
grant-limitation line above the two questions, so the first query was empty of law, exactly as in Maxwell (batch 3)
and Beaird (batch 2); the second and third queries and the packet the twins read (both questions included) were
unaffected. The error was caught from the run log before filing and the run is filed as it was made; a mechanical check
on the packet's first paragraph has been added before deposit. (2) The harness's shared-word title exclusion used
"Energy" for Hoffmann and "Labor" for Sun Valley, so prior writings whose titles contain those words (e.g. National
Labor Relations Board cases) were not retrievable for those cases; as with "Catholic" in St. Mary, this is a builder
item for after the sitting — exclusion by identifier and full title.

This completes the November sitting: eleven cases filed before argument (four in October, seven in November), two run
but unfiled and unscored. The December sitting opens on 30 November 2026.

## Batch 5 — December sitting, part 1, filed 29 November 2026 before argument (scored)

Crowther v. Board of Regents of the University System of Georgia (25-183, argued 30 November), Wassily v. Blanche
(25-842, argued 30 November) and Jouppi v. Alaska (25-246, argued 1 December) were run on 28 November 2026 (23:41–23:47
UTC; runs `20261128T234131Z_crowther_opus55_claude`, `20261128T234200Z_wassily_opus55_claude`,
`20261128T234222Z_jouppi_opus55_claude`, executed by Laurenz Günther; same model, settings, index, harness 1.2 and
template as batch 1; 27 of 27 responses valid, model identity consistent) and **filed on FantasySCOTUS by Raymond Duch
on 29 November 2026, approximately 19:31–19:37 UTC**, one case at a time, each saved once and verified by reload, the
day before the first argument. No Justice was listed as recused. Twins and filed entries: **Crowther Affirm 6–3**
(Sotomayor, Kagan and Jackson reverse) — the first Affirm prediction since batch 1; **Wassily Affirm 5–4** (Sotomayor,
Kagan, Gorsuch and Jackson reverse; Kagan's twin at 0.55, the closest call of the batch); **Jouppi Reverse 8–1** (Alito
alone affirms). The crowd at filing, read immediately after our entries were saved and therefore including them, agrees
with the twins on outcome and split in all three (`crowd_justices_2026-11-29.csv`). Files: `predictions_2026-11-29.csv`,
`outcomes_2026-11-29.csv`, `crowd_justices_2026-11-29.csv`, `packets/OT2026_25-183_Crowther.md`,
`packets/OT2026_25-842_Wassily.md`, `packets/OT2026_25-246_Jouppi.md`, `sealed/RUN_RECORD_2026-11-29.json`,
`sealed/SEALED_HASHES_2026-11-29.csv`, `filing_screenshots/2026-11-29_batch5/`.

The fourth case of the week, Viramontes v. Cook County (25-238, consolidated with Grant v. Higgins, 25-566, argued
2 December; listed on FantasySCOTUS under 25-238 only), was prepared with the other three but its run folder had not
been delivered when this part was filed; it is added as part 2 of this batch when run and filed, before its argument,
or recorded as unfiled and unscored if not. (Filed as part 2 on 30 November; see the next section.)

Alignment is conventional in all three (each petitioner lost below). In Wassily the Attorney General is the respondent,
so a respondent vote is a vote for the government. The United States is amicus for respondents in Crowther and for
respondent in Jouppi.

Packet digests. The packet files approved on 23 November carry a five-line RStudio export header (a YAML block added
when the drafts were opened for review); the harness reads the case title from the first line, so the runs used the
files with those five lines removed, and `RUN_RECORD_2026-11-29.json` records both digests (approved file, and the
header-stripped input the twins read). The published packets are the exact inputs; the approved file minus its first
five lines hashes to the published digest. From batch 6 the deposit checklist requires the first line of the approved
file to be the packet heading.

Retrieval notes. (1) The first query was the question presented itself in all three cases. (2) Title-exclusion tokens
were two-word in every case (Crowther/Regents, Wassily/Blanche, Jouppi/Alaska), and the harness excludes only titles
containing all tokens, so no broad exclusion arose; the builder item from November stays with harness 1.3 for next
Term, harness 1.2 being held fixed through this Term by decision of 24 November.

## Batch 5 — December sitting, part 2, filed 30 November 2026 before argument (scored)

Viramontes v. Cook County (25-238, consolidated with Grant v. Higgins, 25-566; argued 2 December; listed on
FantasySCOTUS under 25-238 only) was run with the other three cases on 28 November 2026 (submitted 23:44 UTC; run
`20261128T234243Z_viramontes_opus55_claude`, batch `msgbatch_012HeELjVAHLMLR3yydhMP2g`, executed by Laurenz Günther;
same model, settings, index, harness 1.2 and template as part 1). One of the nine first answers (Alito's) came back
without the required speculation field, so the harness refused to produce a bench summary; under the rule set that
day, the identical request was resubmitted once on 29 November (batch `msgbatch_01JEqaXXxg7JkmaxXt4ampsG`, 20:26–20:27
UTC) and the invalid first answer was discarded. The vote and probability did not change (petitioner / reverse,
0.95 both times); both answers are kept in the sealed run folder and `RUN_RECORD_2026-11-30.json` records both
response ids. The case was **filed on FantasySCOTUS by Raymond Duch on 30 November 2026, approximately 09:42 UTC**,
saved once and verified by reload, two days before argument. No Justice was listed as recused. Twins and filed entry:
**Reverse 6–3** (Sotomayor, Kagan and Jackson affirm; Kavanaugh and Barrett concur separately, Sotomayor and Jackson
dissent, on the twins' own account). The crowd at filing, read immediately after our entry was saved and therefore
including it, is also Reverse 6–3 with the same three Justices in dissent (`crowd_justices_2026-11-30.csv`). Files:
`predictions_2026-11-30.csv`, `outcomes_2026-11-30.csv`, `crowd_justices_2026-11-30.csv`,
`packets/OT2026_25-238_Viramontes_Grant.md`, `sealed/RUN_RECORD_2026-11-30.json`,
`sealed/SEALED_HASHES_2026-11-30.csv`, `filing_screenshots/2026-11-30_batch5_part2/`.

Alignment is conventional (the petitioners, who challenge the Cook County and Illinois bans, lost below in the Seventh
Circuit). The packet digest note of part 1 applies: the approved file minus its five-line export header hashes to the
published packet, which is the exact input the twins read. One retrieval note: the packet's two case-identifier
exclusions were separated by a semicolon and the harness splits on commas, so they were logged as one key; this had no
effect, because the index ends at Term 2024 and neither case is in it, and it is on the harness 1.3 list.

With part 2 the December sitting's first week is complete: four cases run, four filed before argument, all scored
when decided.

## Batch 6 — December sitting, second week, filed 6 December 2026 before argument (scored)

International Partners for Ethical Care v. Ferguson (25-840, argued 7 December), Republican National Committee v. Mi
Familia Vota (25-1017, argued 8 December), Department of Homeland Security v. D. V. D. (26-426, argued 9 December) and
Grand v. City of University Heights (25-965, argued 9 December) were run on 5 December 2026 (batches submitted 16:50–16:51
UTC and collected 16:52 UTC; runs `20261205T164027Z_ipec_opus55_claude`, `20261205T164140Z_rnc_opus55_claude`,
`20261205T164754Z_dvd_opus55_claude`, `20261205T164904Z_grand_opus55_claude`, executed by Laurenz Günther; same model,
settings, index, harness 1.2 and template as batch 1; 36 of 36 responses valid, one submission per case, no re-runs,
model identity consistent) and **filed on FantasySCOTUS by Raymond Duch on 6 December 2026, approximately 05:40–05:46
UTC**, one case at a time, each saved once and verified by reload, the day before the first argument. No Justice was
listed as recused. Twins and filed entries: **IPEC Reverse 5–4** (Barrett joins Sotomayor, Kagan and Jackson for the
State; her twin at 0.42 is the closest call of the batch); **RNC Reverse 6–3**; **D.V.D. Reverse 6–3**; **Grand Reverse
9–0** (eight twins would vacate and remand on ripeness, Thomas would reverse outright; "vacate and remand" is filed as
Reverse). The crowd at filing, read immediately after our entries were saved and therefore including them, agrees on
outcome in three cases (and on the split in RNC and D.V.D.; in IPEC it has Barrett reversing, 6–3) and **disagrees in
Grand, where a small crowd stands at Affirm 6–3** — the first outcome disagreement between twins and crowd this Term
(`crowd_justices_2026-12-06.csv`). Files: `predictions_2026-12-06.csv`, `outcomes_2026-12-06.csv`,
`crowd_justices_2026-12-06.csv`, `packets/OT2026_25-840_IPEC.md`, `packets/OT2026_25-1017_RNC.md`,
`packets/OT2026_26-426_DVD.md`, `packets/OT2026_25-965_Grand.md`, `sealed/RUN_RECORD_2026-12-06.json`,
`sealed/SEALED_HASHES_2026-12-06.csv`, `filing_screenshots/2026-12-06_batch6/`.

Alignment is conventional in all four (each petitioner lost below). In RNC the United States is a respondent of record
that supports the petitioner; the respondents for scoring are the plaintiffs below (Mi Familia Vota et al.). The United
States is amicus for petitioners in IPEC and Grand. Mootness or dismissal arguments are pending in IPEC and Grand; a case
dismissed is unscored under the rule.

Packets. The approved files are the run inputs this time (first line is the packet heading; no export header), so the
digests in `RUN_RECORD_2026-12-06.json` are those of the files approved on 5 December. The packets were approved two days
behind the planned schedule and reached the executor by email the same afternoon because the record owner's Dropbox was
over quota and not syncing; the run folders were retrieved from dropbox.com and verified from the downloaded copies.

Hold-out. No decision or order of this Court from October Term 2025 is named or described in any packet, although the
parties rely on several; in D.V.D. the Court's interim orders in the same litigation are stated as procedural facts
without attribution and the recorded vote on the September 2026 stay is omitted.

Retrieval notes. (1) The first query was the question presented itself in all four cases (in D.V.D., the Court's own
first question). (2) Title-exclusion tokens were two-word in IPEC, RNC and Grand. **In D.V.D. the harness derived a
single token, "Homeland"**, so every prior case with "Homeland" in its title — DHS v. Thuraissigiam, DHS v. Regents and
others the parties rely on — was excluded from retrieval for all nine twins. This keeps out the interim-order writings in
this litigation, as the hold-out requires, but also narrows the evidence the twins saw; it is recorded here and in the
run record, left unchanged (harness 1.2 is held fixed through the Term), and added to the harness 1.3 list with the
November builder items (exclusion by case identifier or full title rather than by title tokens).

---
Content © 2026 Raymond Duch and Laurenz Günther; released under CC BY 4.0. Research commentary, not legal advice.
