---
title: "GetListByListId"
second_title: "Aspose.Words for .NET"
description: "Retrieve your desired list effortlessly with the GetListByListId method. Access data quickly using a simple list identifier for enhanced efficiency."
type: docs
url: "/net/aspose.words.lists/listcollection/getlistbylistid/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lists/listcollection/getlistbylistid/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:04+00:00"
---
## ListCollection.GetListByListId method {#listcollectiongetlistbylistid-method}

Gets a list by a list identifier.

```csharp
public List GetListByListId(int listId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| listId | Int32 | The list identifier. |

### Return Value {#return-value}

Returns the list object. Returns `null` if a list with the specified identifier was not found.

## Remarks {#remarks}

You don’t normally need to use this method. Most of the time you apply list formatting to paragraphs just by settings the [`List`](../../listformat/list/) property of the [`ListFormat`](../../listformat/) object.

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

* class [List](../../list/)
* class [ListCollection](../)
* namespace [Aspose.Words.Lists](../../../aspose.words.lists/)
* assembly [Aspose.Words](../../../)
