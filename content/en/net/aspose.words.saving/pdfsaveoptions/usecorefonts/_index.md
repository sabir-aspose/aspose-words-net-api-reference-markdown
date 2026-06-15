---
title: "UseCoreFonts"
second_title: "Aspose.Words for .NET"
description: "Optimize your PDFs with PdfSaveOptions! Control font substitution for TrueType fonts like Arial and Times New Roman to enhance document quality."
type: docs
url: "/net/aspose.words.saving/pdfsaveoptions/usecorefonts/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfsaveoptions/usecorefonts/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:03+00:00"
---
## PdfSaveOptions.UseCoreFonts property {#pdfsaveoptionsusecorefonts-property}

Gets or sets a value determining whether or not to substitute TrueType fonts Arial, Times New Roman, Courier New and Symbol with core PDF Type 1 fonts.

```csharp
public bool UseCoreFonts { get; set; }
```

## Remarks {#remarks}

The default value is `false`. When this value is set to `true` Arial, Times New Roman, Courier New and Symbol fonts are replaced in PDF document with corresponding core Type 1 font.

Core PDF fonts, or their font metrics and suitable substitution fonts, are required to be available to any PDF viewer application.

This setting works only for the text in ANSI (Windows-1252) encoding. Non-ANSI text will be written with embedded TrueType font regardless of this setting.

PDF/A and PDF/UA compliance requires all fonts to be embedded. `false` value will be used automatically when saving to PDF/A and PDF/UA.

Core fonts are not supported when saving to PDF 2.0 format. `false` value will be used automatically when saving to PDF 2.0.

This option has a higher priority then [`FontEmbeddingMode`](../fontembeddingmode/) option.

## Examples {#examples}

Shows how enable/disable PDF Type 1 font substitution.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Name = "Arial";
builder.Writeln("Hello world!");
builder.Font.Name = "Courier New";
builder.Writeln("The quick brown fox jumps over the lazy dog.");

// Create a "PdfSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .PDF.
PdfSaveOptions options = new PdfSaveOptions();
// Set the "UseCoreFonts" property to "true" to replace some fonts,
// including the two fonts in our document, with their PDF Type 1 equivalents.
// Set the "UseCoreFonts" property to "false" to not apply PDF Type 1 fonts.
options.UseCoreFonts = useCoreFonts;

doc.Save(ArtifactsDir + "PdfSaveOptions.EmbedCoreFonts.pdf", options);
```

### See Also {#see-also}

* class [PdfSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
