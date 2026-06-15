---
title: "Underline"
second_title: "Aspose.Words for .NET"
description: "Discover DocumentBuilder's Underline property to easily customize font styles. Enhance your documents with versatile underline options for a professional look."
type: docs
url: "/net/aspose.words/documentbuilder/underline/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbuilder/underline/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:06:30+00:00"
---
## DocumentBuilder.Underline property {#documentbuilderunderline-property}

Gets/sets underline type for the current font.

```csharp
public Underline Underline { get; set; }
```

## Examples {#examples}

Shows how to format text inserted by a document builder.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Underline = Underline.Dash;
builder.Font.Color = Color.Blue;
builder.Font.Size = 32;

// The builder applies formatting to its current paragraph and any new text added by it afterward.
builder.Writeln("Large, blue, and underlined text.");

doc.Save(ArtifactsDir + "DocumentBuilder.InsertUnderline.docx");
```

### See Also {#see-also}

* enum [Underline](../../underline/)
* class [DocumentBuilder](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
