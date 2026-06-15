---
title: "PreviousCell"
second_title: "Aspose.Words for .NET"
description: "Access the previous Cell node effortlessly with the Cell PreviousCell property. Enhance your data navigation and streamline your coding process."
type: docs
url: "/net/aspose.words.tables/cell/previouscell/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/cell/previouscell/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:58:20+00:00"
---
## Cell.PreviousCell property {#cellpreviouscell-property}

Gets the previous [`Cell`](../) node.

```csharp
public Cell PreviousCell { get; }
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
