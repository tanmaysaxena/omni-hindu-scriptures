# omni-hindu-scriptures

Normalized Hindu scripture JSON files for the [Omni](https://github.com/tanmaysaxena) interfaith reader.

Served via jsDelivr CDN:
```
https://cdn.jsdelivr.net/gh/tanmaysaxena/omni-hindu-scriptures@main/{book_id}.json
```

## Phase 1 Texts

| File | Text | Chapters | Verses |
|---|---|---|---|
| `bhagavad_gita.json` | Bhagavad Gita | 18 | 700 |
| `tirukkural.json` | Tirukkural | 133 | 1330 |
| `hanuman_chalisa.json` | Hanuman Chalisa | 1 | 43 |
| `yoga_sutras.json` | Yoga Sutras of Patanjali | 4 | 196 |
| `yajur_veda.json` | Yajur Veda | 40 | ~2000 |
| `isha_upanishad.json` | Isha Upanishad | 1 | 18 |
| `mandukya_upanishad.json` | Mandukya Upanishad | 1 | 12 |

## Format

Each file follows:
```json
{
  "book_id": "string",
  "book_name": "string",
  "version": { "code": "string", "name": "string" },
  "chapters": [
    {
      "number": 1,
      "verses": [
        { "number": 1, "en": "...", "hi": "...", "original": "..." }
      ]
    }
  ]
}
```

`hi` and `original` are optional — the adapter falls back to `en` if missing.
