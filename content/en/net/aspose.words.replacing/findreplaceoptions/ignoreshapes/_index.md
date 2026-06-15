---
title: "IgnoreShapes"
second_title: "Aspose.Words for .NET"
description: "Discover the IgnoreShapes property of FindReplaceOptions. Control shape inclusion in text processing with this essential boolean setting for improved accuracy."
type: docs
url: "/net/aspose.words.replacing/findreplaceoptions/ignoreshapes/"
source_url: "https://reference.aspose.com/words/net/aspose.words.replacing/findreplaceoptions/ignoreshapes/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:39+00:00"
---
## FindReplaceOptions.IgnoreShapes property {#findreplaceoptionsignoreshapes-property}

Gets or sets a boolean value indicating either to ignore shapes within a text.

The default value is `false`.

```csharp
public bool IgnoreShapes { get; set; }
```

## Examples {#examples}

Shows how to ignore shapes while replacing text.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("Lorem ipsum dolor sit amet, consectetur adipiscing elit.");
builder.InsertShape(ShapeType.Balloon, 200, 200);
builder.Write("Lorem ipsum dolor sit amet, consectetur adipiscing elit.");

FindReplaceOptions findReplaceOptions = new FindReplaceOptions() { IgnoreShapes = true };
builder.Document.Range.Replace("Lorem ipsum dolor sit amet, consectetur adipiscing elit.Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
    "Lorem ipsum dolor sit amet, consectetur adipiscing elit.", findReplaceOptions);
Assert.That(builder.Document.GetText().Trim(), Is.EqualTo("Lorem ipsum dolor sit amet, consectetur adipiscing elit."));
```

### See Also {#see-also}

* class [FindReplaceOptions](../)
* namespace [Aspose.Words.Replacing](../../../aspose.words.replacing/)
* assembly [Aspose.Words](../../../)
