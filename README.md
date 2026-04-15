# Kurs Ishi Generator (Claude Code Skill)

Farg'ona Davlat Universiteti uslubiy ko'rsatmasiga mos kurs ishini avtomatik generatsiya qiluvchi Claude Code skill.

## Xususiyatlari

- Kurs ishi boblarini `.md` fayllar sifatida yozadi
- Python (`python-docx`) yordamida `.docx` hujjatga yig'adi
- Uslubiy ko'rsatma formatlash talablariga to'liq mos
- Muqova, mundarija, sahifa raqamlari avtomatik
- Diagrammalar (matplotlib) qo'llab-quvvatlanadi
- Kod bloklari Consolas shriftida formatlanadi

## O'rnatish

### 1-usul: Skill faylini nusxalash

```bash
cp kurs-ishi-gen.md ~/.claude/commands/kurs-ishi-gen.md
```

### 2-usul: Qo'lda yaratish

`~/.claude/commands/` papkasiga `kurs-ishi-gen.md` faylini joylashtiring.

## Ishlatish

Claude Code terminalida:

```
/kurs-ishi-gen Sun'iy intellekt asosida yuz aniqlash tizimi
```

## Natija strukturasi

```
documents/
├── config.json           # Metama'lumotlar (talaba, rahbar, mavzu)
├── chapters/
│   ├── 00_muqova.md      # Avtomatik generatsiya
│   ├── 01_mundarija.md   # Avtomatik generatsiya
│   ├── 02_kirish.md      # Kirish (6-8 paragraf)
│   ├── 03_bob1.md        # I BOB - Nazariy asoslar
│   ├── 04_bob2.md        # II BOB - Loyihalash va tahlil
│   ├── 05_bob3.md        # III BOB - Amaliy ishlab chiqish
│   ├── 06_xulosa.md      # Xulosa (6-8 paragraf)
│   ├── 07_adabiyotlar.md # 15-20 ta manba
│   └── 08_ilova.md       # Kod, diagrammalar
├── images/                # Diagrammalar (matplotlib)
├── build_kurs_ishi.py     # MD -> DOCX builder
└── kurs-ishi.docx         # Tayyor hujjat
```

## Formatlash standartlari

Uslubiy ko'rsatma asosida:

| Parametr | Qiymat |
|----------|--------|
| Qog'oz | A4 (21.0 x 29.7 cm) |
| Chap chekka | 2.5 cm |
| O'ng chekka | 1.0 cm |
| Yuqori/pastki | 2.0 cm |
| Shrift | Times New Roman, 14pt |
| Qatorlar oralig'i | 1.5 |
| Abzac chekinishi | 1.5 cm |
| BOB sarlavhalari | 14pt, qalin, KATTA HARF, markaz |
| Kod bloklari | Consolas, 9pt, 1.0 interval |
| Rasm izohlari | 12pt, kursiv, markaz |

## Talablar

- Python 3.10+
- `python-docx` kutubxonasi (`pip install python-docx`)
- `matplotlib` (diagrammalar uchun, ixtiyoriy)

## config.json namunasi

```json
{
  "universitet": "FARG'ONA DAVLAT UNIVERSITETI",
  "vazirliq": "O'ZBEKISTON RESPUBLIKASI OLIY TA'LIM, FAN VA INNOVATSIYALAR VAZIRLIGI",
  "fakultet": "FIZIKA-MATEMATIKA FAKULTETI",
  "yonalish": "60610100 – Kompyuter ilmlari va dasturlash texnologiyalari",
  "guruh": "23.12",
  "talaba": "Kudratullayev Ulug'bek",
  "fan": "INFORMATIKA",
  "mavzu": "Sun'iy intellekt asosida yuz aniqlash tizimi",
  "rahbar": "I.Tojmamatov",
  "yil": "2025",
  "shahar": "Farg'ona"
}
```

## Litsenziya

MIT
