---
title: "FirstColumn"
second_title: "Aspose.Words for .NET"
description: "Discover the FirstColumn property. Easily access the zero-based index of the first column in your table's bookmark range for efficient data management."
type: docs
url: "/net/aspose.words/bookmark/firstcolumn/"
source_url: "https://reference.aspose.com/words/net/aspose.words/bookmark/firstcolumn/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:01:18+00:00"
---
## Bookmark.FirstColumn property {#bookmarkfirstcolumn-property}

Gets the zero-based index of the first column of the table column range associated with the bookmark.

```csharp
public int FirstColumn { get; }
```

## Remarks {#remarks}

Returns **-1** if this bookmark is not a table column bookmark.

## Examples {#examples}

Shows how to get information about table column bookmarks.

```csharp
Document doc = new Document(MyDir + "Table column bookmarks.doc");

foreach (Bookmark bookmark in doc.Range.Bookmarks)
{
    // If a bookmark encloses columns of a table, it is a table column bookmark, and its IsColumn flag set to true.
    Console.WriteLine($"Bookmark: {bookmark.Name}{(bookmark.IsColumn ? " (Column)" : "")}");
    if (bookmark.IsColumn)
    {
        if (bookmark.BookmarkStart.GetAncestor(NodeType.Row) is Row row &&
            bookmark.FirstColumn < row.Cells.Count)
        {
            // Print the contents of the first and last columns enclosed by the bookmark.
            Console.WriteLine(row.Cells[bookmark.FirstColumn].GetText().TrimEnd(ControlChar.CellChar));
            Console.WriteLine(row.Cells[bookmark.LastColumn].GetText().TrimEnd(ControlChar.CellChar));
        }
    }
}
```

### See Also {#see-also}

* class [Bookmark](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
