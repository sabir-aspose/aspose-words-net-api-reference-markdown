---
title: "TextColumns"
second_title: "Aspose.Words for .NET"
description: "Discover the PageSetup TextColumns property, access a versatile collection of text columns to enhance your document layout and formatting effortlessly."
type: docs
url: "/net/aspose.words/pagesetup/textcolumns/"
source_url: "https://reference.aspose.com/words/net/aspose.words/pagesetup/textcolumns/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:56+00:00"
---
## PageSetup.TextColumns property {#pagesetuptextcolumns-property}

Returns a collection that represents the set of text columns.

```csharp
public TextColumnCollection TextColumns { get; }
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

* class [TextColumnCollection](../../textcolumncollection/)
* class [PageSetup](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
