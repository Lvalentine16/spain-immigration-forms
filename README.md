# Spain immigration forms (EX) — open dataset

All 27 official Spanish immigration application forms (*modelos EX*) in one machine-readable list: code, official Spanish
name, English and Ukrainian titles, links to the official PDF and to the editable PDF, plus a plain-language guide where one exists.

- `data/ex-forms.json` — full dataset with metadata (source, retrieval date, codes that no longer exist)
- `data/ex-forms.csv` — the same forms as a flat table

Source: [Ministerio de Inclusión, Seguridad Social y Migraciones — Modelos generales](https://www.inclusion.gob.es/web/migraciones/modelos-generales),
checked on **22 December 2026**. Every PDF link was compared with the official page (54 of 54 match).

## Fields

| Field | Meaning |
|---|---|
| `code` | Form code, e.g. `EX-17` |
| `name_es` | Official name, verbatim (including the official typo in EX-04) |
| `title_en`, `title_uk` | Our translation of the name into English and Ukrainian |
| `category` | `stay`, `residence`, `work`, `family`, `exceptional`, `long-term`, `identity`, `eu-regime`, `brexit`, `minors`, `procedure` |
| `pdf_url`, `pdf_editable_url` | Official PDF and editable PDF on inclusion.gob.es |
| `guide` | Step-by-step guide in Spanish, English and Ukrainian on [guiaextranjeros.es](https://guiaextranjeros.es/en/formularios-ex-extranjeria/), when available |

Codes EX-05, EX-08, EX-12, EX-14, EX-27 and EX-30 are not in the catalogue since Royal Decree 1155/2024 (in force since 20 May 2025).
A PDF with one of those codes is outdated.

## Use it with care

This is not an official source and not legal advice. The forms exist only in Spanish; the English and Ukrainian titles are
our translations. Always download the form from inclusion.gob.es and check the rules for your own case.

Found a changed link or a new form? Open an issue or a pull request.

## Licence

Data: [CC BY 4.0](LICENSE). Credit: «Spain immigration forms dataset, guiaextranjeros.es».

---

## Español

Los 27 formularios oficiales de extranjería (modelos EX) en una lista abierta: código, nombre oficial, título en inglés y
ucraniano, enlace al PDF oficial y al PDF editable, y una guía paso a paso cuando la hay. Fuente: página «Modelos generales»
del Ministerio de Inclusión, revisada el 22 de diciembre de 2026. No es una fuente oficial: descarga siempre el formulario
desde inclusion.gob.es. Guía explicada: [guiaextranjeros.es/formularios-ex-extranjeria](https://guiaextranjeros.es/formularios-ex-extranjeria/).

## Українська

Усі 27 офіційних бланків extranjería (EX) в одному відкритому списку: код, офіційна назва іспанською, назва англійською й
українською, посилання на офіційний PDF і на PDF для заповнення, а також покроковий посібник, якщо він є. Джерело: сторінка
«Modelos generales» Міністерства інклюзії, перевірено 22 грудня 2026. Це не офіційне джерело: завантажуй бланк лише з
inclusion.gob.es. Пояснення українською: [guiaextranjeros.es/uk/formularios-ex-extranjeria](https://guiaextranjeros.es/uk/formularios-ex-extranjeria/).
