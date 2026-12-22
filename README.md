# Spain immigration forms (EX): open dataset

The 27 official application forms (*modelos EX*) published on the "Modelos generales" page of Spain's Ministry of Inclusion,
Social Security and Migration, in one machine-readable list: code, official Spanish name, English and Ukrainian titles,
links to the official PDF and to the editable PDF, plus a related page on guiaextranjeros.es for 12 of the forms.
The PDF files are not included, only their addresses.

- `data/ex-forms.json` holds the full dataset with metadata (source, retrieval date, codes not on the official page)
- `data/ex-forms.csv` holds the same forms as a flat table

In the Zenodo record both files are at the top level, without the `data/` folder.

Source: [Ministerio de Inclusión, Seguridad Social y Migraciones, Modelos generales](https://www.inclusion.gob.es/web/migraciones/modelos-generales),
checked on **22 December 2026**. Every PDF link was compared with the official page (54 of 54 match).

## Fields

| Field | Meaning |
|---|---|
| `code` | Form code, e.g. `EX-17` |
| `name_es` | Official name, verbatim (including the official typo in EX-04) |
| `title_en`, `title_uk` | Our translation of the name into English and Ukrainian |
| `category` | `stay`, `residence`, `work`, `family`, `exceptional`, `long-term`, `identity`, `eu-regime`, `brexit`, `minors`, `procedure` |
| `pdf_url`, `pdf_editable_url` | Official PDF and editable PDF on inclusion.gob.es |
| `guide` | Related page in Spanish, English and Ukrainian on [guiaextranjeros.es](https://guiaextranjeros.es/en/formularios-ex-extranjeria/) (12 of the 27 forms). In the CSV it is split into `guide_es`, `guide_en` and `guide_uk` |
| `note` | Remark on the form, JSON only (EX-04) |

Codes EX-05, EX-08, EX-12, EX-14, EX-27 and EX-30 are not on the official page (checked on 22 December 2026).
A PDF with one of those codes may be outdated, so check the ministry's page before you use it.

EX-31 and EX-32 are the forms of the extraordinary regularisation under Royal Decree 316/2026.
Its application window closed on 30 June 2026.

## Use it with care

This is not an official source and not legal advice. The forms listed here are in Spanish; the English and Ukrainian titles are
our translations. Always download the form from inclusion.gob.es and check the rules for your own case.

Found a changed link or a new form? Open an issue or a pull request.

## Licence

Data: [CC BY 4.0](LICENSE). The licence covers this list, not the ministry's forms. Credit: "Spain immigration forms dataset, guiaextranjeros.es".

This dataset is compiled and maintained by [Guía Extranjeros](https://guiaextranjeros.es/en/legal/).

---

## Español

Los 27 formularios oficiales (modelos EX) de la página «Modelos generales» del Ministerio de Inclusión, en una lista abierta:
código, nombre oficial, título en inglés y ucraniano, enlace al PDF oficial y al PDF editable, y una página relacionada de
guiaextranjeros.es para 12 de ellos. Página revisada el 22 de diciembre de 2026. No es una fuente oficial ni asesoramiento jurídico: descarga siempre el formulario
desde inclusion.gob.es. El plazo para presentar el EX-31 y el EX-32 (regularización extraordinaria, Real Decreto 316/2026)
cerró el 30 de junio de 2026. Guía explicada: [guiaextranjeros.es/formularios-ex-extranjeria](https://guiaextranjeros.es/formularios-ex-extranjeria/).

## Українська

27 офіційних бланків (EX) зі сторінки «Modelos generales» Міністерства інклюзії в одному відкритому списку: код, офіційна
назва іспанською, назва англійською й українською, посилання на офіційний PDF і на PDF для заповнення, а для 12 бланків
ще й пов'язана сторінка на guiaextranjeros.es. Сторінку перевірено 22 грудня 2026. Це не офіційне джерело і не юридична порада: завантажуй бланк лише з
inclusion.gob.es. Строк подачі за EX-31 і EX-32 (надзвичайна регуляризація, Королівський декрет 316/2026) закрився
30 червня 2026. Пояснення українською: [guiaextranjeros.es/uk/formularios-ex-extranjeria](https://guiaextranjeros.es/uk/formularios-ex-extranjeria/).
