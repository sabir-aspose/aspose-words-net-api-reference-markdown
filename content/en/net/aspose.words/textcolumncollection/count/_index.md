---
title: "Count"
second_title: "Aspose.Words for .NET"
description: "Discover the TextColumnCollection Count property to easily access the number of columns in your document's section for enhanced layout control."
type: docs
url: "/net/aspose.words/textcolumncollection/count/"
source_url: "https://reference.aspose.com/words/net/aspose.words/textcolumncollection/count/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:56+00:00"
---
## TextColumnCollection.Count property {#textcolumncollectioncount-property}

Gets the number of columns in the section of a document.

```csharp
public int Count { get; }
```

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
