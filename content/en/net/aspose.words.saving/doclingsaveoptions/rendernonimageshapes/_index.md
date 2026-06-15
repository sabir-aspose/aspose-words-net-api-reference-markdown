---
title: "RenderNonImageShapes"
second_title: "Aspose.Words for .NET"
description: "Enable or disable rendering of non-image shapes when exporting documents to Docling JSON format."
type: docs
url: "/net/aspose.words.saving/doclingsaveoptions/rendernonimageshapes/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/doclingsaveoptions/rendernonimageshapes/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:46+00:00"
---
## DoclingSaveOptions.RenderNonImageShapes property {#doclingsaveoptionsrendernonimageshapes-property}

Gets or sets a value indicating whether non-image shapes should be rendered and written to the output Docling JSON document.

```csharp
public bool RenderNonImageShapes { get; set; }
```

## Remarks {#remarks}

If the property is **false**, non-image shapes are not exported to the output document. The default value is **false**.

## Examples {#examples}

Shows how to save a document into a Docling JSON format.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

DoclingSaveOptions saveOptions = new DoclingSaveOptions();
saveOptions.SaveFormat = SaveFormat.Docling;
// Set to true to render non-image shapes and include them in the output.
// Set to false (default) to exclude non-image shapes from the output.
saveOptions.RenderNonImageShapes = true;

doc.Save(ArtifactsDir + "Document.DoclingJson.json", saveOptions);
```

### See Also {#see-also}

* class [DoclingSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
