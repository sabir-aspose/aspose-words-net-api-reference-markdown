---
title: "Document"
second_title: "Aspose.Words for .NET"
description: "Discover the ListCollection Document property to easily access the owner document and streamline your data management. Unlock efficiency today!"
type: docs
url: "/net/aspose.words.lists/listcollection/document/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lists/listcollection/document/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:02+00:00"
---
## ListCollection.Document property {#listcollectiondocument-property}

Gets the owner document.

```csharp
public DocumentBase Document { get; }
```

## Examples {#examples}

Shows how to verify owner document properties of lists.

```csharp
Document doc = new Document();

ListCollection lists = doc.Lists;
Assert.That(lists.Document, Is.EqualTo(doc));

List docList = lists.Add(ListTemplate.BulletDefault);
Assert.That(docList.Document, Is.EqualTo(doc));

Console.WriteLine("Current list count: " + lists.Count);
Console.WriteLine("Is the first document list: " + (lists[0].Equals(docList)));
Console.WriteLine("ListId: " + docList.ListId);
Console.WriteLine("List is the same by ListId: " + (lists.GetListByListId(1).Equals(docList)));
```

### See Also {#see-also}

* class [DocumentBase](../../../aspose.words/documentbase/)
* class [ListCollection](../)
* namespace [Aspose.Words.Lists](../../../aspose.words.lists/)
* assembly [Aspose.Words](../../../)
