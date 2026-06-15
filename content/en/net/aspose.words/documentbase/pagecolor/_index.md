---
title: "PageColor"
second_title: "Aspose.Words for .NET"
description: "Discover the DocumentBase PageColor property to easily customize your document's page color. Simplify design with this user-friendly feature!"
type: docs
url: "/net/aspose.words/documentbase/pagecolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbase/pagecolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:05:27+00:00"
---
## DocumentBase.PageColor property {#documentbasepagecolor-property}

Gets or sets the page color of the document. This property is a simpler version of [`BackgroundShape`](../backgroundshape/).

```csharp
public Color PageColor { get; set; }
```

## Remarks {#remarks}

This property provides a simple way to specify a solid page color for the document. Setting this property creates and sets an appropriate [`BackgroundShape`](../backgroundshape/).

If the page color is not set (e.g. there is no background shape in the document) returns Empty.

## Examples {#examples}

Shows how to set the background color for all pages of a document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world!");

doc.PageColor = System.Drawing.Color.LightGray;

doc.Save(ArtifactsDir + "DocumentBase.SetPageColor.docx");
```

### See Also {#see-also}

* class [DocumentBase](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
