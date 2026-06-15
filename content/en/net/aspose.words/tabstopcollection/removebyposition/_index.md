---
title: "RemoveByPosition"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove tab stops from your collection with the RemoveByPosition method. Streamline your formatting for enhanced document control!"
type: docs
url: "/net/aspose.words/tabstopcollection/removebyposition/"
source_url: "https://reference.aspose.com/words/net/aspose.words/tabstopcollection/removebyposition/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:52+00:00"
---
## TabStopCollection.RemoveByPosition method {#tabstopcollectionremovebyposition-method}

Removes a tab stop at the specified position from the collection.

```csharp
public void RemoveByPosition(double position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | Double | The position (in points) of the tab stop to remove. |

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

* class [TabStopCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
