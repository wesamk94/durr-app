# Durr · Open Data

The curated religious content of the **Durr** app, exported to JSON so developers and researchers can reuse it.

All texts keep their original Arabic diacritics (tashkeel). Files are UTF-8.

## Files

| File | Items | Structure |
|---|---|---|
| `duas.json` | 27 duas (Kumayl, Jawshan al-Kabir, Abu Hamza al-Thumali, Sabah, Iftitah, Nudba, …) | `id`, `title`, `category`, `text` |
| `weekday_duas.json` | 7 duas, one per day of the week | `id`, `title`, `category`, `text` |
| `ziyarat.json` | 18 ziyarat (Prophet ﷺ, Imam Ali, Imam Hussain, Arbaeen, Ashura, al-Jami'a al-Kabira, …) | `id`, `title`, `category`, `text` |
| `devotions.json` | 4 collections: salawat on the Imams, post-prayer taqibat, munajat, tasbihat | `id`, `title`, `sections[]` → `title`, `text` |
| `hijri_months.json` | Recommended acts for 8 Hijri months (92 sections) | `id`, `month`, `title`, `sections[]` → `title`, `text` |
| `istikhara_quran.json` | 26 Quranic verses with a short meaning, used for istikhara | `id`, `ayah`, `meaning` |

## Example

```json
{
  "id": "dua-01",
  "title": "دعاء كميل بن زياد",
  "category": "أدعية",
  "text": "…"
}
```

## Sources

Content was collected and reviewed manually. Most items cite classical references inside the text, mainly **Mafatih al-Jinan**, **Zad al-Ma'ad**, **al-Iqbal**, **al-Sahifa al-Alawiya** and **al-Sahifa al-Sajjadiya**.

The Holy Quran text used inside the app is not included here; use an authenticated source such as [Tanzil](https://tanzil.net).

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it freely; please credit **Durr** ([durr.app](https://www.durr.app)) as the source.
