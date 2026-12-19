Plant Points app — build notes

App: https://claude.ai/artifact/NfPhh8MYhvQYrNW7mUimU3 (Claude artifact, private to owner)

How it works
Week runs Monday–Sunday (matches the original spreadsheet, which started w/c 22 Jul 2024).
Each plant counts once per week however many days it's logged. Target defaults to 30 (editable in Settings).
Built-in plant list (~230 plants) across vegetables, fruit, pulses & legumes, nuts, seeds, whole grains, herbs & spices, and "other" (coffee, tea, cacao, olive oil). Each plant has alternative names that count as the same plant, e.g. haricot = navy bean, courgette = zucchini, chickpea = garbanzo/hummus, soya = edamame/tofu.
Name matching ignores capitals, plurals and accents. Typos get "Did you mean…?" suggestions (edit-distance matching) instead of being logged as a new plant.
Unknown plants can be added as "my plants" with a category; they then autocomplete like built-in ones.
Optional setting: herbs & spices count as ¼ point (off by default, as the spreadsheet counted them as full points).
History includes the 125 weekly totals from the spreadsheet (22 Jul 2024 – 7 Dec 2026); app-logged weeks replace them from 14 Dec 2026.
Storage
Saved to the user's private area of the artifact's database (synced across devices when signed in to Claude), with a copy in the phone's browser storage.
Backup/restore as JSON text under "Back up my data".
Standalone version (outside Claude)
plant-points-web-app.zip: index.html, manifest, service worker (offline), icons. It's an installable PWA that runs without Claude.
Data is stored on the phone only (no sync). Use the backup file to move or keep data, and paste the Claude version's backup text to carry history over.z
