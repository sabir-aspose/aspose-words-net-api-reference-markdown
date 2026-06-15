---
title: "LineSpacing"
second_title: "Aspose.Words for .NET"
description: "Discover the Font LineSpacing property, which provides the precise line spacing in points, enhancing your text's readability and design."
type: docs
url: "/net/aspose.words/font/linespacing/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/linespacing/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:09+00:00"
---
## Font.LineSpacing property {#fontlinespacing-property}

Returns line spacing of this font (in points).

```csharp
public double LineSpacing { get; }
```

## Examples {#examples}

Shows how to get a font’s line spacing, in points.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Set different fonts for the DocumentBuilder and verify their line spacing.
builder.Font.Name = "Calibri";
Assert.That(builder.Font.LineSpacing, Is.EqualTo(14.6484375d));

builder.Font.Name = "Times New Roman";
Assert.That(builder.Font.LineSpacing, Is.EqualTo(13.798828125d));
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
