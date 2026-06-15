---
title: "Width"
second_title: "Aspose.Words for .NET"
description: "Discover the TextColumnCollection Width property. Easily manage evenly spaced columns for optimal layout and design in your projects."
type: docs
url: "/net/aspose.words/textcolumncollection/width/"
source_url: "https://reference.aspose.com/words/net/aspose.words/textcolumncollection/width/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:16:02+00:00"
---
## TextColumnCollection.Width property {#textcolumncollectionwidth-property}

When columns are evenly spaced, gets the width of the columns.

```csharp
public double Width { get; }
```

## Remarks {#remarks}

Has effect only when [`EvenlySpaced`](../evenlyspaced/) is set to `true`.

## Examples {#examples}

Shows how to create multiple evenly spaced columns in a section.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

TextColumnCollection columns = builder.PageSetup.TextColumns;
columns.Spacing = 100;
columns.SetCount(2);

builder.Writeln("Column 1.");
builder.InsertBreak(BreakType.ColumnBreak);
builder.Writeln("Column 2.");

doc.Save(ArtifactsDir + "PageSetup.ColumnsSameWidth.docx");
```

### See Also {#see-also}

* class [TextColumnCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
