# Abituriyent

Onlayn universitet qəbul sınaq-imtahan platforması (çoxdilli: AZ / EN / RU).
Admin/müəllim paneli — tələbələr, ödəniş izləmə, imtahan nəticələri və analitika.

> **Status:** HTML dizayn prototipi. Bu repo Claude Code ilə real tətbiqə
> (React + Supabase) çevrilmək üçün hazırlanıb. Detallı təlimat:
> [`design_handoff_abituriyent/README.md`](design_handoff_abituriyent/README.md).

## Fayllar
- `Abituriyent App.dc.html` — admin panel (dashboard, ödəniş, nəticələr).
- `Abituriyent Landing.dc.html` — açılış səhifəsi.
- `design_handoff_abituriyent/` — Claude Code üçün tam təhvil paketi
  (README, design token-lar, Supabase cədvəl strukturu, implementasiya planı).
- `support.js`, `image-slot.js`, `world-map.jpg` — prototip asset-ləri.

## Prototipi baxmaq (lokal)
`.dc.html` faylı brauzerdə birbaşa açılmır — sadə lokal server lazımdır:

```bash
# Python varsa:
python3 -m http.server 8000
# sonra brauzerdə: http://localhost:8000/Abituriyent%20App.dc.html
```

## Claude Code ilə davam
Repo qovluğunda `claude` işə sal və de:

> `design_handoff_abituriyent/README.md`-ni oxu və bu dizaynları real
> React + Supabase tətbiqinə çevir.

## Texnologiya (tövsiyə)
React + Vite + TypeScript · Tailwind CSS · shadcn/ui · Supabase (PostgreSQL + Auth)
· Recharts · Vercel deploy.
