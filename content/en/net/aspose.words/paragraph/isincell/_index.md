---
title: "IsInCell"
second_title: "Aspose.Words for .NET"
description: "Discover the Paragraph IsInCell property. Easily determine if a paragraph is a direct child of a Cell, enhancing your document structure and formatting."
type: docs
url: "/net/aspose.words/paragraph/isincell/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraph/isincell/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:13+00:00"
---
## Paragraph.IsInCell property {#paragraphisincell-property}

True if this paragraph is an immediate child of [`Cell`](../../../aspose.words.tables/cell/); false otherwise.

```csharp
public bool IsInCell { get; }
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
