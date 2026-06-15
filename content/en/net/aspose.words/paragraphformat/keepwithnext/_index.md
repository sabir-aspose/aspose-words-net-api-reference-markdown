---
title: "KeepWithNext"
second_title: "Aspose.Words for .NET"
description: "Discover how the ParagraphFormat KeepWithNext property ensures your paragraphs stay together, enhancing document flow and readability for a polished look."
type: docs
url: "/net/aspose.words/paragraphformat/keepwithnext/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraphformat/keepwithnext/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:44+00:00"
---
## ParagraphFormat.KeepWithNext property {#paragraphformatkeepwithnext-property}

True if the paragraph is to remains on the same page as the paragraph that follows it.

```csharp
public bool KeepWithNext { get; set; }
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

* class [ParagraphFormat](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
