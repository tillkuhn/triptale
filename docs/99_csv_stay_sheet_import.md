# 99 New Trip: skeleton entries from a stay-sheet CSV

## Background

Older trips were planned in a spreadsheet; its "StaySheet" tab exports to CSV (samples: Morocco 2025, Balkan 2023, Italy 2024, Java/Lombok 2025). Each stay row holds place and dates, which is enough for a skeleton of the trip: one entry per stay with title, date and places.

## Findings from the four sample files

- Columns A, C, D, E, G, H have the same position in all files; headers differ (`Üs`, `Ü-Town`, extra `Free Storno` column), so never match on headers. Real CSV (quoted commas, emoji, `€`), needs a parser; `jackson-dataformat-csv` fits next to the existing Jackson YAML.
- Dates are German short form (`Sa., Okt. 13`, `Mo., Sept. 29`, `Fr., Juli 18`), no year. Month tokens must match by prefix. Check-in + nights = checkout and the Day numbering (previous day + previous nights) held for every row in all files.
- Year: `Marokko2018Sheet` has weekdays that only fit 2025/2014; the `2024` sheet fits 2019 and 2024. Weekdays repeat every 5-6 years, so they can only verify a year, not find it.
- Junk after the real rows still has a Day number: scratch rows with empty E (2018 file), a summary row `16,Days,Nights (total)`, a `#REF!` in the Day column (2024).
- Column E is not a clean place: `Over the ☁️`, `On Rails`, `Train` (transit nights), `Um Makarska`, `LO Gili T`, `BA Sanur`. Column B is not an ISO country (`ID/BA` = Bali, but `BA` is Bosnia; `IT/DE` for Malta). Not used.
- The last row is a roundtrip home in only 1 of 4 sheets, so "home" cannot be derived.

## Rules

1. Rows: column A numeric, column E non-empty, column G parseable, column D > 0. Stop at the first row with a non-parseable check-in (summary row); skip empty-E and 0-night rows before that (scratch notes, flights home that don't fit the concept).
2. Year from a start date the user is always prompted for when using the CSV import. For each row check weekday of check-in and `checkin + D = checkout`; on a mismatch the preview shows an error and OK stays disabled; hint lists years in ±8 that fit.
3. Entry per row: date = check-in, title = C verbatim (blank = default title), `stop_place` = E, `start_place` = previous row's E, first row = home place. Multi-night stays leave date gaps, that's fine.
4. Body: public line from the trip language, e.g. `3 nights in Salerno` (new `ExportTexts`-style keys, `export.properties` en + de), then `## Private Notes from CSV Import`, `Source: <filename>`, bullet list `Header: value` for non-empty columns of the row.
5. Trip: name from filename (strip leading year, `Sheet`, ` - StaySheet…`), `start_date` = first check-in; `end_date` stays unset.
6. Home place: new `AppSettings.defaultStartPlace` (editable in Edit Settings), prefilled in the preview step, mandatory to confirm.

## Design sketch

- `csv.StaySheet` (new package, no JavaFX): `parse(Path/Reader, int year)` → `Result(List<Stay>, List<String> problems)`; `Stay(day, region, where, nights, town, place, checkin, checkout, Map<String,String> columns)`. Pure, unit-tested with the four samples as test resources (trimmed).
- `NewTripDialog`: "Import CSV…" button next to "Import GPX…", disables the other; opens `StaySheetPreviewDialog` (read-only table: date, nights, title, start, stop; home place field; error line); result as data (`Optional<Result>`), per the dialog contract. `Spec` grows an optional list of skeleton entries.
- `MainController.onNewTrip`: saves the entries via `DiaryEntry.builder`, `addPending` each, like the first entry today.
- Last-used folder is remembered like `loadLastGpxFolder`.

## Decisions on the former open points

- Year: "Import CSV…" always prompts for the start date (a date picker, prefilled with the New Trip start field) before parsing; its year is the sheet's year. The weekday check still guards against a wrong pick.
- `end_date` stays unset, as in New Trip today (rule 5 changes accordingly: only `start_date` = first check-in).
- Entry `activity`: none. Skeleton entries do not copy the trip default.
- An entry with only the "N nights in X" line as public text is fine as a draft.
