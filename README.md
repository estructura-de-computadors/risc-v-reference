<!--
SPDX-FileCopyrightText: 2027 Pedro J. Martinez-Ferrer
SPDX-License-Identifier: CC-BY-NC-SA-4.0
-->

# 📖 RISC-V reference guide

A two-page reference guide to 32-bit RISC-V assembly for the course *Estructura de Computadors* (EC), taught at the Facultat d'Informàtica de Barcelona (FIB), Universitat Politècnica de Catalunya (UPC). It is available in Catalan, Spanish, and English, either as a web page or as a PDF (one A4 sheet, two sides).

## 📚 Documents

- Web page, in the three languages: [estructura-de-computadors.github.io/risc-v-reference](https://estructura-de-computadors.github.io/risc-v-reference)
- PDF in Catalan: [reference-ca.pdf](docs/reference-ca.pdf)
- PDF in Spanish: [reference-es.pdf](docs/reference-es.pdf)
- PDF in English: [reference-en.pdf](docs/reference-en.pdf)

## 📝 Contents

This guide is not a complete description of RISC-V. It only describes the instructions used in the EC course, including:

- RV32I, RV32M, RV32F and Zicsr instructions, and pseudoinstructions with their expansion.
- Integer and floating-point registers, the calling convention, and the activation block.
- Instruction formats and encoding, and the IEEE 754 single- and double-precision formats.
- Exceptions and interrupts: CSR registers and `mcause` codes.
- Specific RARS simulator concepts: system calls, directives, memory map, and particularities.

## 📁 Repository structure

- `reference.md`: the RISC-V reference guide, in the three languages.
- `css/style.css`: design styles of the web page and the PDF.
- `fonts/`: DejaVu fonts to embed in the HTML and PDF files.
- `Makefile`: builds the documents.
- `docs/`: contains the generated web page and PDFs.

## 🛠️ Build

The build needs GNU Make, pandoc, WeasyPrint, and poppler-utils. On Ubuntu, install them with:

```sh
sudo apt update && sudo apt install make pandoc weasyprint poppler-utils
```

Then run `make` in the root folder of the repository to build the web page and the three PDFs in `docs/`. It has been tested with pandoc 3.7 and WeasyPrint 67. **Note that the build will fail if a PDF takes more than two pages.**

## 🤝 Contributing

Ideas and errors can be reported by email (see [Contact details](#-contact-details)). To change the guide yourself, follow these steps:

1. Edit `reference.md`, never the files in `docs/`, which are generated. Text that depends on the language is written three times, side by side, and the style sheet shows only one:

   ```markdown
   [Registres]{.ca}[Registros]{.es}[Registers]{.en}
   ```

   Should two languages share the same text, write it once: `[Valor]{.ca .es}[Value]{.en}`.

2. Run `make` and look at the result in the three languages. Open the PDFs and the web page in both a wide and a narrow window. The build only checks the number of pages (two maximum) but not the content or the layout.

Contributions are distributed under the same license as the reference guide.

## 🔗 Related reference guides

This educative guide belongs to a series:

- [C reference guide](https://github.com/fonaments-dels-ordinadors/c-reference), for the course *Fonaments dels Ordinadors* (FO).
- [RISC-V reference guide](https://github.com/estructura-de-computadors/risc-v-reference), for the course *Estructura de Computadors* (EC).
- [x86 reference guide](https://github.com/pedromartinezferrer/x86-reference), for the course *Arquitectura de Computadors* (AC).

## 👏 Acknowledgements

This work was supported in part by Universitat Politècnica de Catalunya - BarcelonaTech (UPC) [grant number ALECTORS-2025 (R-02883)].

This guide is adapted from the EC course material, © 2027 Fernando Agraz, Adrià Armejach, Roger Baig, Octavio Castillo, Josep-Llorenç Cruz, Agustín Fernández, Pedro José Martínez Ferrer, Miquel Morató and Rubèn Tous, published under the CC BY-NC-SA 4.0 license.

## ⚖️ License

This project is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license (CC BY-NC-SA 4.0). You may copy, share and adapt it if you credit the authors, do not use it commercially, and distribute your adaptations under the same license. See [LICENSE](LICENSE) for the full license text.

The DejaVu fonts have their own license (see [fonts/LICENSE.txt](fonts/LICENSE.txt)).

## 📇 Contact details

Dr. Pedro J. Martinez-Ferrer \
Departament d'Arquitectura de Computadors (DAC) \
Facultat d'Informàtica de Barcelona (FIB) \
Universitat Politècnica de Catalunya - BarcelonaTech (UPC) \
Campus Nord, Edif. D6, C. Jordi Girona 1-3, 08034 Barcelona, Spain \
pedro.martinez.ferrer [at] upc [dot] edu
