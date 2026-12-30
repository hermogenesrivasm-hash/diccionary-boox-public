# Diccionarios rusos para lectores electrónicos (StarDict)

Diccionarios en formato **StarDict**, probados en **Onyx Boox** (NeoReader). Deberían funcionar también en GoldenDict y otros lectores compatibles con StarDict.

| Archivo | Contenido |
|---|---|
| [`diccionarios/ru-es-acentos.zip`](diccionarios/ru-es-acentos.zip) | **Ruso → español.** ~105.000 palabras. |
| [`diccionarios/es-ru-acentos.zip`](diccionarios/es-ru-acentos.zip) | **Español → ruso.** ~78.000 palabras, con el ruso acentuado y sinónimos españoles. |
| [`diccionarios/ru-ru.zip`](diccionarios/ru-ru.zip) | **Ruso → ruso** (Викисловарь). ~380.000 artículos con ejemplos de uso, **sinónimos y antónimos** por acepción, y ~1.800 **siglas** (МГУ, СССР, США) con su significado. |
| [`diccionarios/es-es-libre.zip`](diccionarios/es-es-libre.zip) | **Español → español, libre.** ~96.000 artículos: Wikcionario y el diccionario de **Alemany (1917)**, con formas conjugadas y sinónimos. |

### Qué encuentran

- **Formas declinadas y conjugadas**: книгу → книга, славился → славиться.
- **Palabras con acento marcado**, como en los libros para estudiantes: кни́гу, сде́лал.
- Cada entrada empieza con la palabra **acentuada** y su pronunciación en **AFI**: молоко́ [məɫɐˈko].

### Ruso → español

- Traducciones por acepción, tipo de palabra (sustantivo, verbo, predicativo…).
- Tabla de **declinación / conjugación** al final de la entrada, con acento (ру́ки · руки́).
- Verbos: **aspecto** y su **pareja** (делать → сделать), y el **régimen** de unos 460 verbos frecuentes: *Régimen: помога́ть + dat.*, *ду́мать о + prep.*
- **Ejemplos** de [Tatoeba](https://tatoeba.org) (frases de hablantes nativos), uno por acepción y hasta 4 por artículo: *лук — Лук без стрел — бесполезная вещь. — Un arco es inútil sin las flechas.*
- **Sinónimos y antónimos** rusos con su traducción: *Sin.: тусклый (tenue), неяркий (apagado) · Ant.: яркий (brillante)*.
- Reflexivos (-ся), palabras **antiguas o poéticas** (вран → ворон) y adjetivos numéricos (семнадцатилетний → *de diecisiete años*).
- Traducciones marcadas *"vía inglés"* cuando no hay traducción directa; las que coinciden con la traducción automática directa ruso→español van primero, con ✓. Si solo existe una definición en inglés, se muestra traducida automáticamente (*trad. automática*) junto al inglés original.
- Traducción automática sin conexión: Opus-MT y Opus-MT tc-big (Helsinki-NLP, Apache 2.0 y CC BY 4.0), directa ruso↔español; Index-Translate-2B (IndexTeam/Bilibili, Apache 2.0) para las definiciones difíciles; y Argos Translate (MIT), ruso→inglés→español. Para las definiciones rusas se usan varias y se elige la que, traducida de vuelta al ruso, más se parece al original.

### Español → ruso

- Traducciones agrupadas por acepción, con la acepción en español: *banco — 1. (institución) банк м. 2. (asiento largo) скаме́йка ж.*
- Ruso **acentuado**, con el **género** de los sustantivos (м., ж., ср.) y el **aspecto y la pareja** de los verbos: *hacer — де́лать несов. (сов. сде́лать)*.
- Encuentra las **formas conjugadas** y los **pronombres pegados**: hice → hacer, cantábamos → cantar, dámelo → dar.
- **Régimen** de los verbos rusos (*ayudar — помога́ть + dat.*) y **ejemplos** de Tatoeba por acepción.

### Español libre

- Base: el **Wikcionario** en español, con pronunciación, sinónimos y antónimos.
- Completado con el *Diccionario de la lengua española* de **José Alemany y Bolufer** (1917, dominio público): ~9.300 palabras que el Wikcionario no tiene y ~12.000 acepciones que le faltan, marcadas *Alemany (1917)*. Solo se han incluido las acepciones que siguen vigentes, sin las antiguas, y con el texto escaneado corregido.
- ~6.900 palabras más del Wiktionary en inglés, con la definición traducida automáticamente y el inglés original al lado, marcadas *trad. automática*.
- Encuentra las formas conjugadas, con pronombres pegados y voseo (haciéndole → hacer, cantás → cantar, tumultuaban → tumultuar), femeninos y plurales.

### Instalar en un Onyx Boox

1. Descomprimir el zip.
2. Copiar la carpeta (`ru-es-acentos`, `es-ru-acentos`, `ru-ru` o `es-es-libre`) dentro de la carpeta **`dicts`** de la memoria del Boox.
3. Activar el diccionario en los ajustes de diccionarios. Si había una versión anterior, borrar antes la carpeta vieja.

Ocupan ≈190 MB (ru-es), ≈47 MB (es-ru), ≈255 MB (ru-ru) y ≈115 MB (es-es-libre) descomprimidos (el texto va comprimido en `.dict.dz`).

## Fuentes y licencia

- [FreeDict](https://freedict.org/) / [WikDict](https://www.wikdict.com/) ru-es.
- [Wiktionary](https://www.wiktionary.org/) en ruso, español e inglés, vía [kaikki.org / wiktextract](https://kaikki.org/).
- Formas españolas: Wikcionario y [reader.dict](https://www.reader-dict.com/) (también del Wikcionario).
- Ejemplos: frases de [Tatoeba](https://tatoeba.org) (CC BY 2.0 FR). Régimen de los verbos: lista propia, comprobada con esas frases.
- Acentos también de [OpenRussian.org](https://en.openrussian.org/dictionary) (CC BY-SA 4.0, vía github.com/Badestrand/russian-dictionary) y [Koziev/NLP_Datasets](https://github.com/Koziev/NLP_Datasets) (CC0).
- José Alemany y Bolufer, *Diccionario de la lengua española* (Sopeña, 1917; dominio público), texto del [Internet Archive](https://archive.org/details/diccionariodelal00alemuoft).
- Orden de los sinónimos españoles: [WordNet español](https://github.com/omwn/omw-data) (Multilingual Central Repository, CC BY 3.0) y el tesauro de LibreOffice.
- Conjugaciones españolas: [Wiktionary en inglés](https://en.wiktionary.org/) (vía kaikki.org) y [verbecc](https://github.com/bretttolbert/verbecc) (LGPL), comprobadas con el corrector [RLA-ES](https://github.com/sbosio/rla-es).
- Formas rusas: [pymorphy3](https://github.com/no-plagiarism/pymorphy3) con el diccionario [OpenCorpora](https://opencorpora.org/).

No incluyen texto del diccionario de la Real Academia Española.

Licencia: **[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)** (ver `COPYING` dentro de cada diccionario). Puedes copiarlos, compartirlos y modificarlos citando las fuentes y manteniendo la misma licencia.

---

**English:** Russian–Spanish, Spanish–Russian, Russian (monolingual) and free Spanish (Wiktionary + Alemany 1917, public domain) StarDict dictionaries for e-readers, with inflected and stress-marked forms, IPA, aspect pairs, verb government and Tatoeba examples (CC BY 2.0 FR). Unzip into the `dicts` folder. Built from FreeDict/WikDict, Wiktionary (via kaikki.org) and pymorphy3. CC BY-SA 3.0.

**Русский:** Словари StarDict «русский–испанский» и толковый русский (по Викисловарю) для электронных книг: находят словоформы и слова с ударением, дают МФА и видовые пары глаголов. Распакуйте в папку `dicts`. Лицензия CC BY-SA 3.0.
