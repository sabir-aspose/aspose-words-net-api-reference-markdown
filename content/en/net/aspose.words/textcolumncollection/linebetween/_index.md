---
title: "LineBetween"
second_title: "Aspose.Words for .NET"
description: "Enhance your layout with the TextColumnCollection LineBetween property. Enable vertical lines between columns for a polished, organized look."
type: docs
url: "/net/aspose.words/textcolumncollection/linebetween/"
source_url: "https://reference.aspose.com/words/net/aspose.words/textcolumncollection/linebetween/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:59+00:00"
---
## TextColumnCollection.LineBetween property {#textcolumncollectionlinebetween-property}

When `true`, adds a vertical line between columns.

```csharp
public bool LineBetween { get; set; }
```

## Examples {#examples}

Shows how to separate columns with a vertical line.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Configure the current section's PageSetup object to divide the text into several columns.
// Set the "LineBetween" property to "true" to put a dividing line between columns.
// Set the "LineBetween" property to "false" to leave the space between columns blank.
TextColumnCollection columns = builder.PageSetup.TextColumns;
columns.LineBetween = lineBetween;
columns.SetCount(3);

builder.Writeln("Column 1.");
builder.InsertBreak(BreakType.ColumnBreak);
builder.Writeln("Column 2.");
builder.InsertBreak(BreakType.ColumnBreak);
builder.Writeln("Column 3.");

doc.Save(ArtifactsDir + "PageSetup.VerticalLineBetweenColumns.docx");
```

### See Also {#see-also}

* class [TextColumnCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
