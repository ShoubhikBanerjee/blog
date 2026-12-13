---
title: "MiniPdf Moves to Luovell, Enabling .NET Office-to-PDF Conversion"
slug: "minipdf-moves-to-luovell-enabling-net-office-to-pdf-conversion"
description: "The MiniPdf library has been moved to the Luovell organization, where it continues to provide .NET developers with a lightweight, runtime‑free solution for converting Office documents to PDF."
date: 2026-12-13T22:07:43+05:30
tags: [MiniPdf, NET, PDFConversion, OpenSource]
categories: ["AI", "Software Development", "Document Processing", "Open Source"]
image: "https://avatars.githubusercontent.com/u/112800149?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# MiniPdf Moves to Luovell, Enabling .NET Office-to-PDF Conversion

The MiniPdf library has been moved to the Luovell organization, where it continues to provide .NET developers with a lightweight, runtime‑free solution for converting Office documents to PDF.

## 🔄 Relocation
- MiniPdf development has moved to Luovell.
- Open issues and pull requests should be opened there.
- The repository retains its original history, releases, and existing discussions.

## 📦 What MiniPdf Does
- Office‑to‑PDF conversion for .NET.
- Supports XLSX, DOCX, and PPTX inputs.
- No requirement for Microsoft Office, LibreOffice, Adobe Acrobat, or COM automation at runtime.
- Standalone Native AOT builds run without an installed .NET runtime; binaries are available from Releases.

## 🛠️ Usage
- Add the package: `dotnet add package MiniPdf`.
- Example API calls:
  - `MiniPdf.ConvertToPdf("workbook.xlsx", "workbook.pdf");`
  - `MiniPdf.ConvertToPdf("report.docx", "report.pdf");`
  - `MiniPdf.ConvertToPdf("slides.pptx", "slides.pdf");`
  - `byte[] pdfBytes = MiniPdf.ConvertToPdf("report.docx");`
  - Stream overload:
    ```csharp
    using var input = File.OpenRead("report.docx");
    MiniPdf.ConvertToPdf(input, output);
    ```
- CLI tool:
  - Install: `dotnet tool install --global MiniPdf.Cli`
  - Convert: `minipdf report.docx -o report.pdf`
  - Options: `minipdf workbook.xlsx -o workbook.pdf --compress`

## ⚙️ Configuration Options
- **XLSX specific**:
  - `Sheets = new[] { "Summary" }`
  - `Landscape = true`
  - `FitToPage = true`
  - `Compress = true`
  - Sheet names, 1‑based `SheetIndexes`, orientation, print scale, and fit‑to‑page options apply.
- **DOCX specific**:
  - `PageSize = MiniPdfPageSize.A4`
  - `Margins = new MiniPdfMargins(left: 36, top: 48, right: 36, bottom: 48)`
  - `PageSize` and `Margins` apply to DOCX input.
- **General**:
  - Dimensions use PDF points (72 points = 1 inch).
  - `LowMemory = true` enables low‑memory XLSX conversion (requires writable temporary storage).
  - Features such as formulas, merged cells, and drawings are unsupported and return an error.

## 🖋️ Font Handling
- Register custom fonts: `MiniPdf.RegisterFont("Arial", File.ReadAllBytes(Path.Combine("Fonts", "arial.ttf")));`
- Supply licensed `.ttf` or `.ttc` files containing required glyphs.
- Registrations are process‑wide and should be done once at application startup.
- MiniPdf does not distribute font files.

## 🚀 Deployment Benefits
- No office suite required; conversion runs inside the application or CLI.
- Small deployment surface with minimal dependencies and no external process.
- Works in containers, cloud services, and CI pipelines.
- Apache 2.0 licensed; open development with reproducible visual benchmarks.

## 💡 Scope
- Targets practical document conversion, not full Microsoft Office layout compatibility.


#MiniPdf #.NET #PDFConversion #OpenSource

---

*Source: [mini-software/MiniPdf](https://github.com/mini-software/MiniPdf)*
