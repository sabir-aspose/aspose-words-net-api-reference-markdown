---
title: "ExportTextInputFormFieldAsText"
second_title: "Aspose.Words for .NET"
description: "Discover how the HtmlSaveOptions ExportTextInputFormFieldAsText property optimizes text input form fields for seamless HTML or MHTML saving. Enhance your export process!"
type: docs
url: "/net/aspose.words.saving/htmlsaveoptions/exporttextinputformfieldastext/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/htmlsaveoptions/exporttextinputformfieldastext/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:51:08+00:00"
---
## HtmlSaveOptions.ExportTextInputFormFieldAsText property {#htmlsaveoptionsexporttextinputformfieldastext-property}

Controls how text input form fields are saved to HTML or MHTML. Default value is `false`.

```csharp
public bool ExportTextInputFormFieldAsText { get; set; }
```

## Remarks {#remarks}

When set to `true`, exports text input form fields as normal text. When `false`, exports Word text input form fields as INPUT elements in HTML.

When exporting to EPUB, text input form fields are always saved as text due to requirements of this format.

## Examples {#examples}

Shows how to specify the folder for storing linked images after saving to .html.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

string imagesDir = Path.Combine(ArtifactsDir, "SaveHtmlWithOptions");

if (Directory.Exists(imagesDir))
    Directory.Delete(imagesDir, true);

Directory.CreateDirectory(imagesDir);

// Set an option to export form fields as plain text instead of HTML input elements.
HtmlSaveOptions options = new HtmlSaveOptions(SaveFormat.Html)
{
    ExportTextInputFormFieldAsText = true, 
    ImagesFolder = imagesDir
};

doc.Save(ArtifactsDir + "HtmlSaveOptions.SaveHtmlWithOptions.html", options);
```

### See Also {#see-also}

* class [HtmlSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
