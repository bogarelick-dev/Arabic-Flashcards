# Arabic Study — FSRS-6

Mobile-friendly static website for MSA and Levantine Arabic vocabulary.

- Front: Arabic spelling + transliteration.
- Back: meaning + dialect.
- Shared review queue, four recall ratings, due dates and review history.
- Starts with the learner's existing 20 vocabulary cards.
- Add words individually or in bulk.
- Local browser storage with JSON backup import/export.
- Uses `ts-fsrs` 6.0.1 and explicitly selects `FSRS6Model`, default FSRS-6 weights and 90% desired retention.

## Data and limitations
Data stays in the current browser on the current device. There is no automatic cross-device sync or sign-in. Export backups regularly. The app uses default FSRS-6 weights and does not yet optimize weights from personal history or add separate learning-step middleware. First launch requires internet access to load the package from esm.sh.

## Publish
Upload `index.html` to a static website host. Open the resulting HTTPS website address in Safari. Opening the HTML file directly from Files is not the same as publishing a website.
