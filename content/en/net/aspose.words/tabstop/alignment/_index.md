---
title: "Alignment"
second_title: "Aspose.Words for .NET"
description: "Discover the TabStop Alignment property to easily customize text alignment at tab stops, enhancing your document's layout and readability."
type: docs
url: "/net/aspose.words/tabstop/alignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words/tabstop/alignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:35+00:00"
---
## TabStop.Alignment property {#tabstopalignment-property}

Gets or sets the alignment of text at this tab stop.

```csharp
public TabAlignment Alignment { get; set; }
```

## Examples {#examples}

Shows how to modify the position of the right tab stop in TOC related paragraphs.

```csharp
Document doc = new Document(MyDir + "Table of contents.docx");

// Iterate through all paragraphs with TOC result-based styles; this is any style between TOC and TOC9.
foreach (Paragraph para in doc.GetChildNodes(NodeType.Paragraph, true))
    if (para.ParagraphFormat.Style.StyleIdentifier >= StyleIdentifier.Toc1 &&
        para.ParagraphFormat.Style.StyleIdentifier <= StyleIdentifier.Toc9)
    {
        // Get the first tab used in this paragraph, this should be the tab used to align the page numbers.
        TabStop tab = para.ParagraphFormat.TabStops[0];

        // Replace the first default tab, stop with a custom tab stop.
        para.ParagraphFormat.TabStops.RemoveByPosition(tab.Position);
        para.ParagraphFormat.TabStops.Add(tab.Position - 50, tab.Alignment, tab.Leader);
    }

doc.Save(ArtifactsDir + "Styles.ChangeTocsTabStops.docx");
```

### See Also {#see-also}

* enum [TabAlignment](../../tabalignment/)
* class [TabStop](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
