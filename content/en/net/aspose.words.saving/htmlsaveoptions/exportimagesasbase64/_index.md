---
title: "ExportImagesAsBase64"
second_title: "Aspose.Words for .NET"
description: "Discover the HtmlSaveOptions ExportImagesAsBase64 property to save images in Base64 format for optimized HTML, MHTML, or EPUB output. Enhance your document quality!"
type: docs
url: "/net/aspose.words.saving/htmlsaveoptions/exportimagesasbase64/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/htmlsaveoptions/exportimagesasbase64/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:51:01+00:00"
---
## HtmlSaveOptions.ExportImagesAsBase64 property {#htmlsaveoptionsexportimagesasbase64-property}

Specifies whether images are saved in Base64 format to the output HTML, MHTML or EPUB. Default is `false`.

```csharp
public bool ExportImagesAsBase64 { get; set; }
```

## Remarks {#remarks}

When this property is set to `true` images data are exported directly into the **img** elements and separate files are not created.

## Examples {#examples}

Shows how to save a .html document with images embedded inside it.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

HtmlSaveOptions options = new HtmlSaveOptions
{
    ExportImagesAsBase64 = exportImagesAsBase64,
    PrettyFormat = true
};

doc.Save(ArtifactsDir + "HtmlSaveOptions.ExportImagesAsBase64.html", options);

string outDocContents = File.ReadAllText(ArtifactsDir + "HtmlSaveOptions.ExportImagesAsBase64.html");

Assert.That(exportImagesAsBase64
    ? outDocContents.Contains("<img src=\"data:image/png;base64")
    : outDocContents.Contains("<img src=\"HtmlSaveOptions.ExportImagesAsBase64.001.png\""), Is.True);
```

Shows how to embed fonts inside a saved HTML document.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

HtmlSaveOptions options = new HtmlSaveOptions
{
    ExportFontsAsBase64 = true,
    CssStyleSheetType = CssStyleSheetType.Embedded,
    PrettyFormat = true
};

doc.Save(ArtifactsDir + "HtmlSaveOptions.ExportFontsAsBase64.html", options);
```

### See Also {#see-also}

* class [HtmlSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
