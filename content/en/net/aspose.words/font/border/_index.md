---
title: "Border"
second_title: "Aspose.Words for .NET"
description: "Discover the Font Border property, which provides a customizable Border object to enhance your font styling and design flexibility."
type: docs
url: "/net/aspose.words/font/border/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/border/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:07:56+00:00"
---
## Font.Border property {#fontborder-property}

Returns a [`Border`](../../border/) object that specifies border for the font.

```csharp
public Border Border { get; }
```

## Examples {#examples}

Shows how to insert a string surrounded by a border into a document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Border.Color = Color.Green;
builder.Font.Border.LineWidth = 2.5d;
builder.Font.Border.LineStyle = LineStyle.DashDotStroker;

builder.Write("Text surrounded by green border.");

doc.Save(ArtifactsDir + "Border.FontBorder.docx");
```

### See Also {#see-also}

* class [Border](../../border/)
* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
