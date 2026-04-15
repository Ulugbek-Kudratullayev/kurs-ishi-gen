# Kurs ishi generatori (Markdown + DOCX)

Foydalanuvchi mavzuni beradi, sen boblarni `.md` fayllar sifatida yozib, keyin Python skript orqali `.docx` hujjatiga yig'asan.

Mavzu: $ARGUMENTS

---

## Ish tartibi

### 1-qadam: Loyiha papkasini tayyorlash

Joriy papkada quyidagi strukturani yarat:

```
documents/
├── config.json          # Metama'lumotlar (talaba, rahbar, mavzu)
├── chapters/            # Boblar .md formatda
│   ├── 00_muqova.md
│   ├── 01_mundarija.md
│   ├── 02_kirish.md
│   ├── 03_bob1.md
│   ├── 04_bob2.md
│   ├── 05_bob3.md
│   ├── 06_xulosa.md
│   ├── 07_adabiyotlar.md
│   └── 08_ilova.md
├── images/              # Diagrammalar (matplotlib)
└── build_kurs_ishi.py   # MD -> DOCX builder
```

### 2-qadam: config.json yaratish

```json
{
  "universitet": "FARG'ONA DAVLAT UNIVERSITETI",
  "vazirliq": "O'ZBEKISTON RESPUBLIKASI OLIY TA'LIM, FAN VA INNOVATSIYALAR VAZIRLIGI",
  "fakultet": "FIZIKA-MATEMATIKA FAKULTETI",
  "kafedra": "AMALIY MATEMATIKA VA INFORMATIKA KAFEDRASI",
  "yonalish": "60610100 – Kompyuter ilmlari va dasturlash texnologiyalari",
  "guruh": "23.12",
  "talaba": "[Talaba ismi]",
  "fan": "INFORMATIKA",
  "mavzu": "[MAVZU NOMI]",
  "rahbar": "I.Tojmamatov",
  "rahbar_lavozimi": "katta o'qituvchi",
  "yil": "2025",
  "shahar": "Farg'ona"
}
```

Foydalanuvchidan mavzu kelganda, config.json dagi `mavzu` maydonini to'ldir. Qolgan maydonlarni default qoldir (foydalanuvchi keyin o'zgartiradi).

### 3-qadam: Har bir bobni .md formatda yozish

Har bir .md fayl quyidagi formatda bo'lsin:

#### Markdown qoidalari

```markdown
# BOB SARLAVHASI

## 1.1. Bo'lim sarlavhasi

Oddiy paragraf matni. Har bir paragraf kamida 5-6 qatordan iborat bo'lsin.
Akademik uslubda, ilmiy til bilan yozing.

**Qalin matn** ko'rinishida muhim atamalarni ajratish mumkin.

*Kursiv matn* ko'rinishida izohlar uchun.

- Oddiy ro'yxat elementi
- Ikkinchi element

1. Tartiblangan ro'yxat
2. Ikkinchi element

> Iqtibos bloki (manba ko'rsatiladi)

![Rasm izohi](images/diagram1.png)

```python
# Kod bloki
print("Hello")
```
```

#### 00_muqova.md

Bu fayl bo'sh qoldiriladi. Muqova sahifasi config.json dan avtomatik generatsiya qilinadi.

```markdown
<!-- Muqova sahifasi config.json dan generatsiya qilinadi -->
```

#### 01_mundarija.md

Bu fayl ham bo'sh. Mundarija avtomatik generatsiya qilinadi.

```markdown
<!-- Mundarija avtomatik generatsiya qilinadi -->
```

#### 02_kirish.md

```markdown
# KIRISH

[Mavzuning dolzarbligi haqida 2-3 paragraf. Zamonaviy texnologiyalarning rivojlanishi,
statistik ma'lumotlar va havolalar bilan]

[Muammoning qo'yilishi - 1-2 paragraf]

Kurs ishining maqsadi — [aniq maqsad].

Kurs ishining vazifalari:
- [vazifa 1];
- [vazifa 2];
- [vazifa 3];
- [vazifa 4];
- [vazifa 5].

Tadqiqot obyekti — [obyekt].

Tadqiqot predmeti — [predmet].

[Amaliy ahamiyati haqida 1-2 paragraf]

[Tadqiqot metodologiyasi haqida 1 paragraf]

[Ish tuzilmasining qisqacha tavsifi - 1 paragraf]
```

**Kirish kamida 6-8 paragrafdan iborat bo'lishi shart.**

#### 03_bob1.md — Nazariy qism

```markdown
# I BOB. [NAZARIY ASOSLAR SARLAVHASI]

## 1.1. [Birinchi bo'lim sarlavhasi]

[Kamida 5-7 paragraf. Har bir paragraf 5-6 qator.
Mavzuning nazariy asoslari, tarixiy ma'lumotlar,
asosiy tushunchalar va atamalar.]

## 1.2. [Ikkinchi bo'lim sarlavhasi]

[Kamida 5-7 paragraf. Mavjud yechimlar tahlili,
texnologiyalar qiyoslash, afzallik va kamchiliklar.]

## 1.3. [Uchinchi bo'lim sarlavhasi]

[Kamida 5-7 paragraf. Tanlangan yondashuv asoslash,
metodologiya va nazariy xulosalar.]
```

#### 04_bob2.md — Loyihalash / Tahlil

```markdown
# II BOB. [LOYIHALASH SARLAVHASI]

## 2.1. [Birinchi bo'lim]

[Masalaning qo'yilishi, texnik talablar,
tizim arxitekturasi.]

## 2.2. [Ikkinchi bo'lim]

[Ma'lumotlar bazasi loyihalash, algoritmlar,
dasturiy ta'minot tanlash.]

## 2.3. [Uchinchi bo'lim]

[Loyihalash natijalari, sxemalar, diagrammalar.]
```

#### 05_bob3.md — Amaliy ishlab chiqish

```markdown
# III BOB. [AMALIY ISHLAB CHIQISH SARLAVHASI]

## 3.1. [Birinchi bo'lim]

[Dastur kodini ishlab chiqish, realizatsiya.]

## 3.2. [Ikkinchi bo'lim]

[Sinash va testlash natijalari.]

## 3.3. [Uchinchi bo'lim]

[Natijalar tahlili, samaradorlik ko'rsatkichlari.]
```

#### 06_xulosa.md

```markdown
# XULOSA

[Umumiy xulosa - 1-2 paragraf]

[I bob natijalari - 1 paragraf]

[II bob natijalari - 1 paragraf]

[III bob natijalari - 1 paragraf]

[Amaliy natijalar - 1 paragraf]

[Rivojlantirish yo'nalishlari - 1-2 paragraf]
```

**Xulosa kamida 6-8 paragrafdan iborat bo'lishi shart.**

#### 07_adabiyotlar.md

```markdown
# FOYDALANILGAN ADABIYOTLAR

1. Muallif I.F. (2023). Kitob nomi. Nashriyot nomi.
2. Muallif I.F. (2022). Maqola nomi. Jurnal nomi, 5(2), 45-52.
3. Muallif I.F. (2024). Veb-resurs nomi. https://example.com
```

**15-20 ta manba bo'lishi shart. Tartib: kitoblar, maqolalar, internet manbalar.**

#### 08_ilova.md

```markdown
# ILOVALAR

## Ilova 1. [Dastur kodi]

```python
# Asosiy modul kodi
...
```

## Ilova 2. [Qo'shimcha materiallar]

[Jadvallar, diagrammalar, ekran rasmlari]
```

### 4-qadam: Diagrammalar yaratish (matplotlib)

`documents/images/` papkasiga kamida 5-8 ta diagramma yarat:

1. **arxitektura.png** — Tizim arxitekturasi (box diagramma)
2. **er_diagramma.png** — Ma'lumotlar bazasi ER diagrammasi
3. **oqim.png** — Asosiy jarayon oqim diagrammasi
4. **qiyoslash.png** — Texnologiyalar qiyosiy tahlili (bar chart)
5. **natijalar.png** — Test/sinash natijalari (bar/pie chart)
6. **foydalanuvchi.png** — Foydalanuvchi baholash natijalari

Diagramma uslubi:
```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt

plt.rcParams['font.size'] = 11
plt.rcParams['figure.figsize'] = (10, 6)
plt.rcParams['figure.dpi'] = 150

COLORS = ['#2196F3', '#4CAF50', '#FF9800', '#F44336', '#9C27B0', '#00BCD4']
```

Har bir diagramma .md faylda `![izoh](images/fayl.png)` sifatida ishlatiladi.

### 5-qadam: build_kurs_ishi.py yaratish

Quyidagi Python skriptni `documents/build_kurs_ishi.py` fayliga yoz:

```python
#!/usr/bin/env python3
"""
Kurs ishi builder: .md fayllarni o'qib .docx hujjat yaratadi.
Uslubiy ko'rsatma talablariga mos formatlash.
"""

import json
import os
import re
import sys
from pathlib import Path

from docx import Document
from docx.shared import Pt, Cm, Inches, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH
from docx.enum.section import WD_ORIENT
from docx.oxml.ns import qn
from docx.oxml import OxmlElement


# ============================================================
# KONFIGURATSIYA
# ============================================================
BASE_DIR = Path(__file__).parent
CHAPTERS_DIR = BASE_DIR / "chapters"
IMAGES_DIR = BASE_DIR / "images"
CONFIG_FILE = BASE_DIR / "config.json"
OUTPUT_FILE = BASE_DIR / "kurs-ishi.docx"


def load_config():
    with open(CONFIG_FILE, "r", encoding="utf-8") as f:
        return json.load(f)


# ============================================================
# WORD HUJJAT YORDAMCHI FUNKSIYALARI
# ============================================================
class DocBuilder:
    def __init__(self, config):
        self.doc = Document()
        self.config = config
        self.figure_counter = 0
        self.page_number = 0
        self._setup_styles()
        self._setup_page()

    def _setup_page(self):
        """Sahifa sozlamalari - uslubiy ko'rsatmaga mos."""
        section = self.doc.sections[0]
        section.page_width = Cm(21.0)
        section.page_height = Cm(29.7)
        section.left_margin = Cm(2.5)
        section.right_margin = Cm(1.0)
        section.top_margin = Cm(2.0)
        section.bottom_margin = Cm(2.0)

    def _setup_styles(self):
        """Asosiy uslublarni sozlash."""
        style = self.doc.styles['Normal']
        font = style.font
        font.name = 'Times New Roman'
        font.size = Pt(14)
        pf = style.paragraph_format
        pf.line_spacing = 1.5
        pf.space_before = Pt(0)
        pf.space_after = Pt(0)
        pf.first_line_indent = Cm(1.5)

    def set_font(self, run, name="Times New Roman", size=14, bold=False,
                 italic=False, color=None):
        run.font.name = name
        run.font.size = Pt(size)
        run.bold = bold
        run.italic = italic
        if color:
            run.font.color.rgb = RGBColor(*color)

    # ----------------------------------------------------------
    # MUQOVA SAHIFASI
    # ----------------------------------------------------------
    def add_cover_page(self):
        c = self.config

        lines = [
            (c.get("vazirliq", ""), 14, True),
            (c.get("universitet", ""), 14, True),
            (c.get("fakultet", ""), 14, True),
        ]

        for text, size, bold in lines:
            p = self.doc.add_paragraph()
            p.alignment = WD_ALIGN_PARAGRAPH.CENTER
            pf = p.paragraph_format
            pf.space_before = Pt(0)
            pf.space_after = Pt(0)
            pf.line_spacing = 1.5
            pf.first_line_indent = Cm(0)
            run = p.add_run(text)
            self.set_font(run, size=size, bold=bold)

        self._add_empty_lines(3)

        info_lines = [
            f"{c.get('yonalish', '')} yo'nalishi",
            f"{c.get('guruh', '')}-guruh talabasi",
            c.get("talaba", "[Talaba ismi]"),
        ]
        for text in info_lines:
            p = self.doc.add_paragraph()
            p.alignment = WD_ALIGN_PARAGRAPH.CENTER
            pf = p.paragraph_format
            pf.space_before = Pt(0)
            pf.space_after = Pt(0)
            pf.line_spacing = 1.5
            pf.first_line_indent = Cm(0)
            run = p.add_run(text)
            self.set_font(run, size=14)

        self._add_empty_lines(2)

        fan_line = f'"{c.get("fan", "INFORMATIKA")}" fanidan'
        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.CENTER
        pf = p.paragraph_format
        pf.space_before = Pt(0)
        pf.space_after = Pt(0)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(0)
        run = p.add_run(fan_line)
        self.set_font(run, size=16, bold=True)

        mavzu_line = f'"{c.get("mavzu", "[MAVZU]")}" mavzusidagi'
        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.CENTER
        pf = p.paragraph_format
        pf.space_before = Pt(0)
        pf.space_after = Pt(0)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(0)
        run = p.add_run(mavzu_line)
        self.set_font(run, size=16, bold=True)

        self._add_empty_lines(1)

        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.CENTER
        pf = p.paragraph_format
        pf.space_before = Pt(0)
        pf.space_after = Pt(0)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(0)
        run = p.add_run("KURS ISHI")
        self.set_font(run, size=28, bold=True)

        self._add_empty_lines(3)

        rahbar_text = (
            f"Kurs ishi rahbari:                    "
            f"{c.get('rahbar', '')}"
        )
        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.LEFT
        pf = p.paragraph_format
        pf.space_before = Pt(0)
        pf.space_after = Pt(0)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(0)
        pf.left_indent = Cm(7)
        run = p.add_run(rahbar_text)
        self.set_font(run, size=14)

        self._add_empty_lines(4)

        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.CENTER
        pf = p.paragraph_format
        pf.space_before = Pt(0)
        pf.space_after = Pt(0)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(0)
        shahar = c.get("shahar", "Farg'ona")
        yil = c.get("yil", "2025")
        footer = f"{shahar} {yil}"
        run = p.add_run(footer)
        self.set_font(run, size=14)

        self.add_page_break()

    # ----------------------------------------------------------
    # MUNDARIJA
    # ----------------------------------------------------------
    def add_toc(self, chapters_data):
        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.CENTER
        pf = p.paragraph_format
        pf.space_before = Pt(0)
        pf.space_after = Pt(12)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(0)
        run = p.add_run("MUNDARIJA")
        self.set_font(run, size=14, bold=True)

        page_num = 3
        for item in chapters_data:
            level = item.get("level", 0)
            title = item.get("title", "")
            if not title or title == "MUNDARIJA":
                continue

            p = self.doc.add_paragraph()
            p.alignment = WD_ALIGN_PARAGRAPH.JUSTIFY
            pf = p.paragraph_format
            pf.space_before = Pt(0)
            pf.space_after = Pt(0)
            pf.line_spacing = 1.5

            is_chapter = level == 1
            if level == 2:
                pf.first_line_indent = Cm(1.5)
            else:
                pf.first_line_indent = Cm(0)

            dots_count = max(3, 60 - len(title) - len(str(page_num)))
            dots = "." * dots_count
            full_text = f"{title} {dots} {page_num}"

            run = p.add_run(full_text)
            self.set_font(run, size=14, bold=is_chapter)

            if level == 1:
                page_num += 8
            else:
                page_num += 3

        self.add_page_break()

    # ----------------------------------------------------------
    # MARKDOWN PARSER
    # ----------------------------------------------------------
    def parse_md_file(self, filepath):
        with open(filepath, "r", encoding="utf-8") as f:
            content = f.read()

        if content.strip().startswith("<!--"):
            return

        lines = content.split("\n")
        i = 0
        in_code_block = False
        code_lines = []
        code_lang = ""

        while i < len(lines):
            line = lines[i]

            # Kod bloki boshlanishi/tugashi
            if line.strip().startswith("```"):
                if in_code_block:
                    self._add_code_block("\n".join(code_lines))
                    code_lines = []
                    in_code_block = False
                else:
                    in_code_block = True
                    code_lang = line.strip()[3:]
                i += 1
                continue

            if in_code_block:
                code_lines.append(line)
                i += 1
                continue

            stripped = line.strip()

            # Bo'sh qator
            if not stripped:
                i += 1
                continue

            # H1 sarlavha (BOB yoki bo'lim nomi)
            if stripped.startswith("# "):
                title = stripped[2:].strip()
                self._add_chapter_heading(title)
                i += 1
                continue

            # H2 sarlavha (bo'lim)
            if stripped.startswith("## "):
                title = stripped[3:].strip()
                self._add_section_heading(title)
                i += 1
                continue

            # H3 sarlavha
            if stripped.startswith("### "):
                title = stripped[4:].strip()
                self._add_subsection_heading(title)
                i += 1
                continue

            # Rasm
            img_match = re.match(r'!\[(.+?)\]\((.+?)\)', stripped)
            if img_match:
                caption = img_match.group(1)
                img_path = img_match.group(2)
                self._add_image(img_path, caption)
                i += 1
                continue

            # Iqtibos
            if stripped.startswith("> "):
                text = stripped[2:]
                self._add_quote(text)
                i += 1
                continue

            # Tartibsiz ro'yxat
            if stripped.startswith("- "):
                items = []
                while i < len(lines) and lines[i].strip().startswith("- "):
                    items.append(lines[i].strip()[2:])
                    i += 1
                self._add_bullet_list(items)
                continue

            # Tartiblangan ro'yxat
            ol_match = re.match(r'^(\d+)[\.\)] ', stripped)
            if ol_match:
                items = []
                while i < len(lines):
                    ol_m = re.match(r'^(\d+)[\.\)] (.+)',
                                    lines[i].strip())
                    if ol_m:
                        items.append(ol_m.group(2))
                        i += 1
                    else:
                        break
                self._add_numbered_list(items)
                continue

            # Oddiy paragraf (inline markdown bilan)
            para_lines = [stripped]
            i += 1
            while i < len(lines):
                next_line = lines[i].strip()
                if (not next_line or next_line.startswith("#") or
                    next_line.startswith("```") or
                    next_line.startswith("- ") or
                    next_line.startswith("> ") or
                    next_line.startswith("![") or
                    re.match(r'^\d+[\.\)] ', next_line)):
                    break
                para_lines.append(next_line)
                i += 1

            full_text = " ".join(para_lines)
            self._add_paragraph(full_text)

    # ----------------------------------------------------------
    # HUJJAT ELEMENTLARI
    # ----------------------------------------------------------
    def _add_chapter_heading(self, text):
        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.CENTER
        pf = p.paragraph_format
        pf.space_before = Pt(12)
        pf.space_after = Pt(6)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(0)
        run = p.add_run(text.upper())
        self.set_font(run, size=14, bold=True)

    def _add_section_heading(self, text):
        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.CENTER
        pf = p.paragraph_format
        pf.space_before = Pt(12)
        pf.space_after = Pt(6)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(0)
        run = p.add_run(text)
        self.set_font(run, size=14, bold=True)

    def _add_subsection_heading(self, text):
        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.LEFT
        pf = p.paragraph_format
        pf.space_before = Pt(8)
        pf.space_after = Pt(4)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(1.5)
        run = p.add_run(text)
        self.set_font(run, size=14, bold=True)

    def _add_paragraph(self, text):
        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.JUSTIFY
        pf = p.paragraph_format
        pf.space_before = Pt(0)
        pf.space_after = Pt(0)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(1.5)
        self._add_formatted_text(p, text)

    def _add_formatted_text(self, paragraph, text):
        """Inline markdown formatlarni qayta ishlash."""
        parts = re.split(r'(\*\*.*?\*\*|\*.*?\*)', text)
        for part in parts:
            if part.startswith("**") and part.endswith("**"):
                run = paragraph.add_run(part[2:-2])
                self.set_font(run, size=14, bold=True)
            elif part.startswith("*") and part.endswith("*"):
                run = paragraph.add_run(part[1:-1])
                self.set_font(run, size=14, italic=True)
            else:
                run = paragraph.add_run(part)
                self.set_font(run, size=14)

    def _add_bullet_list(self, items):
        for item in items:
            p = self.doc.add_paragraph()
            p.alignment = WD_ALIGN_PARAGRAPH.JUSTIFY
            pf = p.paragraph_format
            pf.space_before = Pt(0)
            pf.space_after = Pt(0)
            pf.line_spacing = 1.5
            pf.first_line_indent = Cm(0)
            pf.left_indent = Cm(2.0)
            run = p.add_run(f"- {item}")
            self.set_font(run, size=14)

    def _add_numbered_list(self, items):
        for idx, item in enumerate(items, 1):
            p = self.doc.add_paragraph()
            p.alignment = WD_ALIGN_PARAGRAPH.JUSTIFY
            pf = p.paragraph_format
            pf.space_before = Pt(0)
            pf.space_after = Pt(0)
            pf.line_spacing = 1.5
            pf.first_line_indent = Cm(0)
            pf.left_indent = Cm(2.0)
            run = p.add_run(f"{idx}. {item}")
            self.set_font(run, size=14)

    def _add_quote(self, text):
        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.JUSTIFY
        pf = p.paragraph_format
        pf.space_before = Pt(4)
        pf.space_after = Pt(4)
        pf.line_spacing = 1.5
        pf.first_line_indent = Cm(0)
        pf.left_indent = Cm(2.0)
        run = p.add_run(f"\u201c{text}\u201d")
        self.set_font(run, size=14, italic=True)

    def _add_code_block(self, code_text):
        for line in code_text.split("\n"):
            p = self.doc.add_paragraph()
            p.alignment = WD_ALIGN_PARAGRAPH.LEFT
            pf = p.paragraph_format
            pf.space_before = Pt(0)
            pf.space_after = Pt(0)
            pf.line_spacing = 1.0
            pf.first_line_indent = Cm(0)
            run = p.add_run(line)
            self.set_font(run, name="Consolas", size=9)

    def _add_image(self, img_path, caption):
        full_path = BASE_DIR / img_path
        if not full_path.exists():
            p = self.doc.add_paragraph()
            p.alignment = WD_ALIGN_PARAGRAPH.CENTER
            pf = p.paragraph_format
            pf.first_line_indent = Cm(0)
            run = p.add_run(f"[Rasm topilmadi: {img_path}]")
            self.set_font(run, size=12, italic=True)
            return

        p = self.doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.CENTER
        pf = p.paragraph_format
        pf.space_before = Pt(6)
        pf.space_after = Pt(3)
        pf.line_spacing = 1.0
        pf.first_line_indent = Cm(0)
        run = p.add_run()
        run.add_picture(str(full_path), width=Cm(15))

        self.figure_counter += 1
        p2 = self.doc.add_paragraph()
        p2.alignment = WD_ALIGN_PARAGRAPH.CENTER
        pf2 = p2.paragraph_format
        pf2.space_before = Pt(2)
        pf2.space_after = Pt(8)
        pf2.line_spacing = 1.5
        pf2.first_line_indent = Cm(0)
        run2 = p2.add_run(f"{self.figure_counter}-rasm. {caption}")
        self.set_font(run2, size=12, italic=True)

    def _add_empty_lines(self, count=1):
        for _ in range(count):
            p = self.doc.add_paragraph()
            pf = p.paragraph_format
            pf.space_before = Pt(0)
            pf.space_after = Pt(0)
            pf.line_spacing = 1.5
            pf.first_line_indent = Cm(0)
            run = p.add_run("")
            self.set_font(run, size=14)

    def add_page_break(self):
        self.doc.add_page_break()

    def add_page_numbers(self):
        """Sahifa raqamlarini qo'shish (pastki markazda)."""
        for section in self.doc.sections:
            footer = section.footer
            footer.is_linked_to_previous = False
            p = footer.paragraphs[0] if footer.paragraphs else footer.add_paragraph()
            p.alignment = WD_ALIGN_PARAGRAPH.CENTER
            pf = p.paragraph_format
            pf.first_line_indent = Cm(0)

            run = p.add_run()
            fld_char_begin = OxmlElement('w:fldChar')
            fld_char_begin.set(qn('w:fldCharType'), 'begin')
            run._element.append(fld_char_begin)

            run2 = p.add_run()
            instr_text = OxmlElement('w:instrText')
            instr_text.set(qn('xml:space'), 'preserve')
            instr_text.text = ' PAGE '
            run2._element.append(instr_text)

            run3 = p.add_run()
            fld_char_end = OxmlElement('w:fldChar')
            fld_char_end.set(qn('w:fldCharType'), 'end')
            run3._element.append(fld_char_end)

    # ----------------------------------------------------------
    # ASOSIY BUILD
    # ----------------------------------------------------------
    def build(self):
        config = self.config

        # 1. Muqova
        self.add_cover_page()

        # 2. Boblarni o'qish va sarlavhalar yig'ish (TOC uchun)
        chapter_files = sorted(CHAPTERS_DIR.glob("*.md"))
        chapters_data = []
        for cf in chapter_files:
            with open(cf, "r", encoding="utf-8") as f:
                content = f.read()
            if content.strip().startswith("<!--"):
                continue
            for line in content.split("\n"):
                stripped = line.strip()
                if stripped.startswith("# "):
                    chapters_data.append({
                        "level": 1,
                        "title": stripped[2:].strip().upper()
                    })
                elif stripped.startswith("## "):
                    chapters_data.append({
                        "level": 2,
                        "title": stripped[3:].strip()
                    })

        # 3. Mundarija
        self.add_toc(chapters_data)

        # 4. Har bir bobni qayta ishlash
        for cf in chapter_files:
            name = cf.stem
            if name in ("00_muqova", "01_mundarija"):
                continue
            self.parse_md_file(cf)
            if name not in ("08_ilova",):
                self.add_page_break()

        # 5. Sahifa raqamlari
        self.add_page_numbers()

        # 6. Saqlash
        self.doc.save(str(OUTPUT_FILE))
        return OUTPUT_FILE


# ============================================================
# MAIN
# ============================================================
def main():
    if not CONFIG_FILE.exists():
        print(f"XATO: {CONFIG_FILE} topilmadi!")
        sys.exit(1)

    if not CHAPTERS_DIR.exists():
        print(f"XATO: {CHAPTERS_DIR} papkasi topilmadi!")
        sys.exit(1)

    md_files = list(CHAPTERS_DIR.glob("*.md"))
    if not md_files:
        print("XATO: chapters/ papkasida .md fayllar topilmadi!")
        sys.exit(1)

    config = load_config()
    builder = DocBuilder(config)
    output = builder.build()

    # Statistika
    total_chars = 0
    total_images = builder.figure_counter
    for mf in md_files:
        total_chars += mf.read_text(encoding="utf-8").__len__()

    print(f"\n{'='*50}")
    print(f"  KURS ISHI MUVAFFAQIYATLI YARATILDI!")
    print(f"{'='*50}")
    print(f"  Fayl:    {output}")
    print(f"  Hajm:    {total_chars:,} belgi")
    print(f"  Rasmlar: {total_images} ta")
    print(f"  Boblar:  {len(md_files)} ta .md fayl")
    print(f"{'='*50}\n")


if __name__ == "__main__":
    main()
```

### 6-qadam: Build va tekshirish

1. Barcha .md fayllar yozilgandan keyin quyidagi buyruqni ishga tushir:

```bash
cd documents && python build_kurs_ishi.py
```

2. Python topilmasa, quyidagi yo'llarni sinab ko'r:
   - `/c/Users/user/AppData/Local/Programs/Python/Python312/python.exe`
   - `python3`
   - `py`

3. `python-docx` o'rnatilmagan bo'lsa:
```bash
pip install python-docx
```

4. Yakunida foydalanuvchiga xabar ber:
   - Fayl manzili
   - Hujjat tuzilishi (boblar ro'yxati)
   - Rasmlar soni
   - Matn hajmi

---

## Matn yozish qoidalari

### Til va uslub
- Matn **O'ZBEK tilida** yozilsin (lotin alifbosi)
- **Akademik uslubda**, ilmiy til bilan
- Har bir bo'lim kamida **5-7 paragraf**dan iborat bo'lsin
- Har bir paragraf kamida **5-6 qator**dan iborat bo'lsin
- Manbalarga havola: "Muallif (yil)" formatida

### Taqiqlangan
- Hech qanday matnni ingliz tilida yozma (atamalar bundan mustasno)
- Paragraflarni qisqa qilma — har biri substantiv bo'lsin
- Ro'yxatlarni paragraf o'rniga ishlatma

### Formatlash standartlari (uslubiy ko'rsatma asosida)
- **Qog'oz**: A4 (21.0 x 29.7 cm)
- **Chekka**: chap 2.5 cm, o'ng 1.0 cm, yuqori 2.0 cm, pastki 2.0 cm
- **Shrift**: Times New Roman, 14pt
- **Qatorlar oralig'i**: 1.5
- **Abzac chekinishi**: 1.5 cm
- **BOB sarlavhalari**: 14pt, qalin, KATTA HARFDA, markazda
- **Bo'lim sarlavhalari**: 14pt, qalin, markazda
- **Kod bloklari**: Consolas, 9pt, 1.0 interval
- **Rasm izohlari**: 12pt, kursiv, markazda

### Adabiyotlar formati
```
Kitob:    Muallif I.F. (Yil). Kitob nomi. Nashriyot.
Maqola:   Muallif I.F. (Yil). Maqola nomi. Jurnal, tom(son), bet-bet.
Internet: Muallif I.F. (Yil). Resurs nomi. URL
Qaror:    O'zbekiston Respublikasi Vazirlar Mahkamasi. (Yil). Qaror nomi.
```
