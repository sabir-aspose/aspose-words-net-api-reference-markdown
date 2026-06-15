---
title: "Spacing"
second_title: "Aspose.Words for .NET"
description: "Discover the TextColumnCollection Spacing property, effortlessly manage column spacing in points for a polished, professional layout. Enhance your design today!"
type: docs
url: "/net/aspose.words/textcolumncollection/spacing/"
source_url: "https://reference.aspose.com/words/net/aspose.words/textcolumncollection/spacing/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:16:01+00:00"
---
## TextColumnCollection.Spacing property {#textcolumncollectionspacing-property}

When columns are evenly spaced, gets or sets the amount of space between each column in points.

```csharp
public double Spacing { get; set; }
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
