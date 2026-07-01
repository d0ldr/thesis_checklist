# Thesis Checklist

A comprehensive checklist document for thesis submissions at Halmstad University School of Information Technology.

## Contents

This repository contains a LaTeX-based thesis checklist covering:

- **Table of Criteria**: Essential requirements for thesis submission acceptance
- **References**: Guidelines for proper citation formatting (IEEE/Vancouver style)
- **Figures**: Requirements for figure quality, numbering, and captions
- **Tables**: Guidelines for table structure and formatting
- **Equations**: Requirements for equation numbering and reference

## Building the PDF

### Prerequisites

- LaTeX distribution (e.g., TeX Live 2024 or later)
- `make` utility

### Build Instructions

To compile the thesis checklist to PDF:

```bash
make
```

This will run `pdflatex` twice to ensure all cross-references and the version control table are properly resolved.

### Clean

To remove auxiliary LaTeX files:

```bash
make clean
```

This removes `.aux`, `.log`, `.out`, `.toc`, and other temporary files.

## Version Control

The document maintains a version control table at the top of the first page:

- **Original date**: July 1, 2026 — Initial release
- **Major updates**: Manually updated for significant content or structural changes
- **Minor editings**: Automatically updated to the current date with each compilation

## Author

Pererik Andreasson  
Halmstad University School of Information Technology, Halmstad, Sweden

## License

This work is provided as-is for educational purposes at Halmstad University.
