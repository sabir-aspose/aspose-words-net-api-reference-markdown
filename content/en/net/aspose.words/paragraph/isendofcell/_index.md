---
title: "IsEndOfCell"
second_title: "Aspose.Words for .NET"
description: "Discover the IsEndOfCell property for paragraphs. Learn how to identify if a paragraph is the last in a cell, enhancing your document structure."
type: docs
url: "/net/aspose.words/paragraph/isendofcell/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraph/isendofcell/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:09+00:00"
---
## Paragraph.IsEndOfCell property {#paragraphisendofcell-property}

True if this paragraph is the last paragraph in a [`Cell`](../../../aspose.words.tables/cell/); false otherwise.

```csharp
public bool IsEndOfCell { get; }
```

## Examples {#examples}

Shows how to set a table to stay together on the same page.

```csharp
Document doc = new Document(MyDir + "Table spanning two pages.docx");
Table table = doc.FirstSection.Body.Tables[0];

// Enabling KeepWithNext for every paragraph in the table except for the
// last ones in the last row will prevent the table from splitting across multiple pages.
foreach (Cell cell in table.GetChildNodes(NodeType.Cell, true))
    foreach (Paragraph para in cell.Paragraphs)
    {
        Assert.That(para.IsInCell, Is.True);

        if (!(cell.ParentRow.IsLastRow && para.IsEndOfCell))
            para.ParagraphFormat.KeepWithNext = true;
    }

doc.Save(ArtifactsDir + "Table.KeepTableTogether.docx");
```

### See Also {#see-also}

* class [Paragraph](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
