---
title: "PreviousRow"
second_title: "Aspose.Words for .NET"
description: "Access the PreviousRow property to easily retrieve the prior Row node, enhancing your data navigation and streamlining your coding workflow."
type: docs
url: "/net/aspose.words.tables/row/previousrow/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/row/previousrow/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:58:59+00:00"
---
## Row.PreviousRow property {#rowpreviousrow-property}

Gets the previous [`Row`](../) node.

```csharp
public Row PreviousRow { get; }
```

## Remarks {#remarks}

The method can be used when you need to have typed access to table rows. If a [`StructuredDocumentTag`](../../../aspose.words.markup/structureddocumenttag/) node is found in a table instead of a row, it is automatically traversed to get a row contained within.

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

* class [Row](../)
* namespace [Aspose.Words.Tables](../../../aspose.words.tables/)
* assembly [Aspose.Words](../../../)
