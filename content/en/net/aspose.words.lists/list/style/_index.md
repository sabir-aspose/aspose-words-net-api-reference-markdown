---
title: "Style"
second_title: "Aspose.Words for .NET"
description: "Discover the List Style property to define and customize your lists effectively. Enhance your web design with unique styling options!"
type: docs
url: "/net/aspose.words.lists/list/style/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lists/list/style/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:58+00:00"
---
## List.Style property {#liststyle-property}

Gets the list style that this list references or defines.

```csharp
public Style Style { get; }
```

## Remarks {#remarks}

If this list is not associated with a list style, the property will return `null`.

A list could be a reference to a list style, in this case [`IsListStyleReference`](../isliststylereference/) will be `true`.

A list could be a definition of a list style, in this case [`IsListStyleDefinition`](../isliststyledefinition/) will be `true`. Such a list cannot be applied to paragraphs in the document directly.

## Examples {#examples}

Shows how to create a list style and use it in a document.

```csharp
Document doc = new Document();

// A list allows us to organize and decorate sets of paragraphs with prefix symbols and indents.
// We can create nested lists by increasing the indent level. 
// We can begin and end a list by using a document builder's "ListFormat" property. 
// Each paragraph that we add between a list's start and the end will become an item in the list.
// We can contain an entire List object within a style.
Style listStyle = doc.Styles.Add(StyleType.List, "MyListStyle");

List list1 = listStyle.List;

Assert.That(list1.IsListStyleDefinition, Is.True);
Assert.That(list1.IsListStyleReference, Is.False);
Assert.That(list1.IsMultiLevel, Is.True);
Assert.That(list1.Style, Is.EqualTo(listStyle));

// Change the appearance of all list levels in our list.
foreach (ListLevel level in list1.ListLevels)
{
    level.Font.Name = "Verdana";
    level.Font.Color = Color.Blue;
    level.Font.Bold = true;
}

DocumentBuilder builder = new DocumentBuilder(doc);

builder.Writeln("Using list style first time:");

// Create another list from a list within a style.
List list2 = doc.Lists.Add(listStyle);

Assert.That(list2.IsListStyleDefinition, Is.False);
Assert.That(list2.IsListStyleReference, Is.True);
Assert.That(list2.Style, Is.EqualTo(listStyle));

// Add some list items that our list will format.
builder.ListFormat.List = list2;
builder.Writeln("Item 1");
builder.Writeln("Item 2");
builder.ListFormat.RemoveNumbers();

builder.Writeln("Using list style second time:");

// Create and apply another list based on the list style.
List list3 = doc.Lists.Add(listStyle);
builder.ListFormat.List = list3;
builder.Writeln("Item 1");
builder.Writeln("Item 2");
builder.ListFormat.RemoveNumbers();

builder.Document.Save(ArtifactsDir + "Lists.CreateAndUseListStyle.docx");
```

### See Also {#see-also}

* class [Style](../../../aspose.words/style/)
* class [List](../)
* namespace [Aspose.Words.Lists](../../../aspose.words.lists/)
* assembly [Aspose.Words](../../../)
