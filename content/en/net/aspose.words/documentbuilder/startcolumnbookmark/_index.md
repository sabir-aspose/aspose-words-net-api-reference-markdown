---
title: "StartColumnBookmark"
second_title: "Aspose.Words for .NET"
description: "Use DocumentBuilder's StartColumnBookmark method to easily mark table cell positions as column bookmarks, enhancing document navigation and organization."
type: docs
url: "/net/aspose.words/documentbuilder/startcolumnbookmark/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbuilder/startcolumnbookmark/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:06:27+00:00"
---
## DocumentBuilder.StartColumnBookmark method {#documentbuilderstartcolumnbookmark-method}

Marks the current position in the document as a column bookmark start. The position must be in a table cell.

```csharp
public BookmarkStart StartColumnBookmark(string bookmarkName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| bookmarkName | String | Name of the bookmark. |

### Return Value {#return-value}

The bookmark start node that was just created.

## Remarks {#remarks}

A column bookmark covers one or more columns in a range of rows. To create a valid bookmark you need to call both `StartColumnBookmark` and [`EndColumnBookmark`](../endcolumnbookmark/) with the same *bookmarkName* parameter.

Badly formed bookmarks or bookmarks with duplicate names will be ignored when the document is saved.

The actual position of the inserted [`BookmarkStart`](../../bookmarkstart/) node may differ from the current document builder position.

## Examples {#examples}

Shows how to create a column bookmark.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.StartTable();

builder.InsertCell();
// Cells 1,2,4,5 will be bookmarked.
builder.StartColumnBookmark("MyBookmark_1");
// Badly formed bookmarks or bookmarks with duplicate names will be ignored when the document is saved.
builder.StartColumnBookmark("MyBookmark_1");
builder.StartColumnBookmark("BadStartBookmark");
builder.Write("Cell 1");

builder.InsertCell();
builder.Write("Cell 2");

builder.InsertCell();
builder.Write("Cell 3");

builder.EndRow();

builder.InsertCell();
builder.Write("Cell 4");

builder.InsertCell();
builder.Write("Cell 5");
builder.EndColumnBookmark("MyBookmark_1");
builder.EndColumnBookmark("MyBookmark_1");

builder.InsertCell();
builder.Write("Cell 6");

builder.EndRow();
builder.EndTable();

doc.Save(ArtifactsDir + "Bookmarks.CreateColumnBookmark.docx");
```

### See Also {#see-also}

* class [BookmarkStart](../../bookmarkstart/)
* class [DocumentBuilder](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
