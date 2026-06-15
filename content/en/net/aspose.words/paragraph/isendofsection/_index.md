---
title: "IsEndOfSection"
second_title: "Aspose.Words for .NET"
description: "Discover the Paragraph IsEndOfSection property, identify if a paragraph is the last in a section's main text for enhanced document structure and clarity."
type: docs
url: "/net/aspose.words/paragraph/isendofsection/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraph/isendofsection/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:11+00:00"
---
## Paragraph.IsEndOfSection property {#paragraphisendofsection-property}

True if this paragraph is the last paragraph in the [`Body`](../../body/) (main text story) of a [`Section`](../../section/); false otherwise.

```csharp
public bool IsEndOfSection { get; }
```

## Examples {#examples}

Shows how to insert the contents of one document to a bookmark in another document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.StartBookmark("InsertionPoint");
builder.Write("We will insert a document here: ");
builder.EndBookmark("InsertionPoint");

Document docToInsert = new Document();
builder = new DocumentBuilder(docToInsert);

builder.Write("Hello world!");

docToInsert.Save(ArtifactsDir + "NodeImporter.InsertAtMergeField.docx");

Bookmark bookmark = doc.Range.Bookmarks["InsertionPoint"];
InsertDocument(bookmark.BookmarkStart.ParentNode, docToInsert);

Assert.That(doc.GetText().Trim(), Is.EqualTo("We will insert a document here: " +
                "\rHello world!"));
```

Shows how to insert the contents of one document to a bookmark in another document (InsertDocument).

```csharp
/// <summary>
/// Inserts the contents of a document after the specified node.
/// </summary>
static void InsertDocument(Node insertionDestination, Document docToInsert)
{
    if (insertionDestination.NodeType == NodeType.Paragraph || insertionDestination.NodeType == NodeType.Table)
    {
        CompositeNode destinationParent = insertionDestination.ParentNode;

        NodeImporter importer =
            new NodeImporter(docToInsert, insertionDestination.Document, ImportFormatMode.KeepSourceFormatting);

        // Loop through all block-level nodes in the section's body,
        // then clone and insert every node that is not the last empty paragraph of a section.
        foreach (Section srcSection in docToInsert.Sections.OfType<Section>())
            foreach (Node srcNode in srcSection.Body)
            {
                if (srcNode.NodeType == NodeType.Paragraph)
                {
                    Paragraph para = (Paragraph)srcNode;
                    if (para.IsEndOfSection && !para.HasChildNodes)
                        continue;
                }

                Node newNode = importer.ImportNode(srcNode, true);

                destinationParent.InsertAfter(newNode, insertionDestination);
                insertionDestination = newNode;
            }
    }
    else
    {
        throw new ArgumentException("The destination node should be either a paragraph or table.");
    }
}
```

### See Also {#see-also}

* class [Paragraph](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
