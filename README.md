# Nomadic Way Tour — вэб сайт

Утас: 7788-5540 · Япон дахь түнш: YAMON Co., Inc (+81 90-7137-8420) · Хэл: Монгол / English / 한국어 / 日本語 / 中文

## Бүтэц

| Файл | Юу байдаг |
|---|---|
| `index.html` | Сайтын загвар, 5 хэлний бичвэр |
| `img/` | Лого, монгол аяллын үндсэн зураг |
| `CNAME` | Домэйн (`nomadicwaytour.com`). Устгаж болохгүй |

## Аяллаа хаана засах вэ

Аялал, үнэ, хөтөлбөр, виз зөвлөгөө бүгд Google Drive дээрх 4 Google Sheets файлаас уншигдана:

- Nomadic Way - Солонгос аялал
- Nomadic Way - Япон аялал
- Nomadic Way - Хятад аялал
- Nomadic Way - Дотоодын аялал

Файл бүрийн «Заавар» tab-д бөглөх дүрэм бий. Засвар хадгалагдсанаас хойш хэдэн минутын дотор сайтад гарна, кодод хүрэх шаардлагагүй.

Сайт sheet-ийг уншихын тулд файл бүр **«Холбоостой хэн ч харах боломжтой» (Anyone with the link – Viewer)** тохиргоотой байх ёстой.

Sheet-ийн ID өөрчлөгдвөл `index.html` доторх `const SHEETS={...}` хэсгийг шинэчилнэ.

## GitHub Pages

Repo → Settings → Pages → Branch: `main`, `/ (root)`. Custom domain: `nomadicwaytour.com`, Enforce HTTPS.
