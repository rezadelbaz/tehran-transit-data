# tehran-transit-data — داده‌ی باز مترو تهران از توخط

داده‌ی ایستگاه‌ها و خطوط مترو تهران و «راهنمای واگن» که مسافرهای [توخط](https://tookhat.ir) ثبت کرده‌اند، به‌صورت JSON ساده.
اگر خطایی دیدی یا داده‌ای کم است، Pull Request بفرست؛ تغییرهای تأییدشده در توخط هم اعمال می‌شود.

**English:** Open data for the Tehran Metro from [Tookhat](https://tookhat.ir), a free Tehran transit planner: stations (Persian names, coordinates, lines, amenities), lines (ordered stations, segment lengths) and a crowd-sourced *wagon guide* (which car to board for the nearest exit or transfer). Pull requests with corrections are welcome.

آخرین به‌روزرسانی / Last updated: 2026-12-03

## فایل‌ها / Files

| فایل | محتوا | مجوز |
|---|---|---|
| `stations.json` | 149 ایستگاه: `id` (نام لاتین، شناسه‌ی ثابت)، `name_fa`، `lat`/`lon` (WGS84)، `lines`، `interchange`، `active`، `amenities_fa` | ODbL 1.0 |
| `lines.json` | 7 خط: `id`، `name_fa`، `color`، `stations` (ترتیب از یک پایانه تا دیگری)، `branch_stations`، `segments` (`from`، `to`، `km`) | ODbL 1.0 |
| `wagon-guide.json` | 0 راهنما: `station`، `line`، `toward` (پایانه‌ای که قطار به سمتش می‌رود)، `purpose` (`exit` / `transfer`)، `transfer_to`، `wagon` (از جلوی قطار، از ۱)، `votes`، `total_votes` | CC BY 4.0 |
| `meta.json` | تاریخ ساخت، تعداد رکوردها و مجوز هر فایل | — |

شناسه‌ی ایستگاه‌ها (`id`) در همه‌ی فایل‌ها یکی است. راهنمای واگن فقط وقتی آمده که دست‌کم 2 مسافر روی یک واگن توافق داشته‌اند. هیچ اطلاعات شخصی (نام، شناسه‌ی کاربر، IP، زمان رأی) در این داده نیست.

## مجوز / License

- **`stations.json` و `lines.json`:** بر پایه‌ی [tehran-metro-data](https://github.com/mostafa-kheibary/tehran-metro-data) و تحت مجوز **[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/)**؛ استفاده و تغییر آزاد است، به شرط ذکر منبع و انتشار پایگاه‌داده‌ی تغییریافته با همین مجوز.
  *Derived from tehran-metro-data and licensed under ODbL 1.0 (share-alike).*
- **داده‌ی توخط (`wagon-guide.json`):** تحت مجوز **[Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**.
  *Tookhat's own data is licensed under CC BY 4.0.*

**ذکر منبع / Attribution:** «داده از [توخط — tookhat.ir](https://tookhat.ir)» و برای ایستگاه‌ها و خطوط، tehran-metro-data هم.
*"Data: Tookhat (https://tookhat.ir)" — plus tehran-metro-data for stations and lines.*

ساعت حرکت قطارها در این مخزن نیست (داده‌ی [metto](https://github.com/aliinreallife/metto) با مجوز AGPL-3.0 است).
