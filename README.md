# Durr · درر

**An Islamic companion app for daily worship, built by [Oscar Tech](https://github.com/wesamk94/oscar-tech) · 2025**

[![Google Play](https://img.shields.io/badge/Google%20Play-Download-34A853?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.oscartech.samapp.samapp)
[![Website](https://img.shields.io/badge/Web-durr.app-0A66C2)](https://www.durr.app/)

> **صدقة جارية لشهداء العراق، وإلى روح والدي رحمه الله.**
> جُمع هذا المحتوى ورُوجع يدوياً بجهد طويل، ونضعه اليوم بين أيديكم مفتوحاً، حتى يبني عليه المطورون تطبيقاتهم ومشاريعهم بسهولة وسرعة.
>
> *A continuous charity (sadaqa jariya) for the martyrs of Iraq and for the soul of my late father. This content was collected and reviewed by hand over a long time. It is now open, so developers can build on it quickly and easily.*

---

## ✨ Features

| Section | What it offers |
|---|---|
| 📖 **Holy Quran** | Full text and high-quality recitation by Sheikh Abdul Basit Abdul Samad |
| 🕌 **Prayer times** | Times by the user's location, with **Qibla direction** |
| 📅 **Calendar** | Hijri calendar with conversion between Hijri, Gregorian and Solar dates |
| 🤲 **Supplications (Adʿiya)** | Curated duas, plus daily adhkar and ziyarat for each day of the week |
| 🕋 **Ziyarat** | Major ziyarat, including Arbaeen and the Prophet's ziyara |
| 📜 **Fatwas** | Religious rulings from trusted sources |
| 💬 **Sermons & wisdom** | Articles on Ahl al-Bayt, Karbala and Imam Hussain (AS) |
| 📿 **Digital tasbih** | Limited and unlimited counters |
| 🔮 **Istikhara** | Two methods: by the Holy Quran and by the method of Imam Ali (AS) |
| 🧭 **Visitors' guide** | Guidance and etiquette for visiting Imam Hussain (AS) |

---

## 📚 Content curation

All religious content is **collected and reviewed manually** from trusted sources, not scraped or auto-generated. Each item is checked before publishing.

---

## 🗂️ Open data

The app's curated content is available as JSON in [`data/`](data/), with full Arabic diacritics:

| File | Content |
|---|---|
| [`duas.json`](data/duas.json) | 27 duas |
| [`weekday_duas.json`](data/weekday_duas.json) | 7 duas, one per weekday |
| [`ziyarat.json`](data/ziyarat.json) | 18 ziyarat |
| [`devotions.json`](data/devotions.json) | Salawat, taqibat, munajat and tasbihat (41 sections) |
| [`hijri_months.json`](data/hijri_months.json) | Recommended acts for 8 Hijri months (92 sections) |
| [`istikhara_quran.json`](data/istikhara_quran.json) | 26 verses with meanings for istikhara |

Details and field descriptions: [`data/README.md`](data/README.md).

**License:** data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use it freely; please credit **Durr** as the source.

---

## 🛠️ Built with

Flutter (Dart) · Android · Web (durr.app) · Location services · Audio streaming

---

<sub>App source code is proprietary. Package: `com.oscartech.samapp` · © Oscar Tech</sub>
