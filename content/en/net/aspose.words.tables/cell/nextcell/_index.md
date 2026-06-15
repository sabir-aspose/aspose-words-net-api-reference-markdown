---
title: "NextCell"
second_title: "Aspose.Words for .NET"
description: "Discover the NextCell property to easily access the next Cell node, enhancing your data management and streamlining your workflow."
type: docs
url: "/net/aspose.words.tables/cell/nextcell/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/cell/nextcell/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:58:17+00:00"
---
## Cell.NextCell property {#cellnextcell-property}

Gets the next [`Cell`](../) node.

```csharp
public Cell NextCell { get; }
```

## Remarks {#remarks}

The method can be used when you need to have typed access to cells of a [`Row`](../../row/). If a [`StructuredDocumentTag`](../../../aspose.words.markup/structureddocumenttag/) node is found in a row instead of a cell, it is automatically traversed to get a cell contained within.

## Examples {#examples}

Shows how to enumerate through all table cells.

```csharp
Document doc = new Document(MyDir + "Tables.docx");
Table table = doc.FirstSection.Body.Tables[0];

// Enumerate through all cells of the table.
for (Row row = table.FirstRow; row != null; row = row.NextRow)
{
    for (Cell cell = row.FirstCell; cell != null; cell = cell.NextCell)
    {
        Console.WriteLine(cell.GetText());
    }
}
```

### See Also {#see-also}

* class [Cell](../)
* namespace [Aspose.Words.Tables](../../../aspose.words.tables/)
* assembly [Aspose.Words](../../../)
