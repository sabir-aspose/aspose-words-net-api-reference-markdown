---
title: "Italic"
second_title: "Aspose.Words for .NET"
description: "Discover the Font Italic property! Easily format text in italics to enhance readability and style in your designs. Boost your typography today!"
type: docs
url: "/net/aspose.words/font/italic/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/italic/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:07+00:00"
---
## Font.Italic property {#fontitalic-property}

True if the font is formatted as italic.

```csharp
public bool Italic { get; set; }
```

## Examples {#examples}

Shows how to write italicized text using a document builder.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Size = 36;
builder.Font.Italic = true;
builder.Writeln("Hello world!");

doc.Save(ArtifactsDir + "Font.Italic.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
