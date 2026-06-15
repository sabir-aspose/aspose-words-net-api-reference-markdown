---
title: "AddSingleLevelList"
second_title: "Aspose.Words for .NET"
description: "Effortlessly create and add a single-level list to your document with the ListCollection AddSingleLevelList method, enhancing organization and clarity."
type: docs
url: "/net/aspose.words.lists/listcollection/addsinglelevellist/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lists/listcollection/addsinglelevellist/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:01+00:00"
---
## ListCollection.AddSingleLevelList method {#listcollectionaddsinglelevellist-method}

Creates a new single level list based on the predefined template and adds it to the list collection in the document.

```csharp
public List AddSingleLevelList(ListTemplate listTemplate)
```

## Examples {#examples}

Shows how to create a new single level list based on the predefined template.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
ListCollection listCollection = doc.Lists;

// Creates the bulleted list from BulletCircle template.
List bulletedList = listCollection.AddSingleLevelList(ListTemplate.BulletCircle);

// Writes the bulleted list to the resulting document.
builder.Writeln("Bulleted list starts below:");
builder.ListFormat.List = bulletedList;
builder.Writeln("Item 1");
builder.Writeln("Item 2");
builder.ListFormat.RemoveNumbers();

// Creates the numbered list from NumberUppercaseLetterDot template.
List numberedList = listCollection.AddSingleLevelList(ListTemplate.NumberUppercaseLetterDot);

// Writes the numbered list to the resulting document.
builder.Writeln("Numbered list starts below:");
builder.ListFormat.List = numberedList;
builder.Writeln("Item 1");
builder.Writeln("Item 2");

doc.Save(ArtifactsDir + "Lists.AddSingleLevelList.docx");
```

### See Also {#see-also}

* class [List](../../list/)
* enum [ListTemplate](../../listtemplate/)
* class [ListCollection](../)
* namespace [Aspose.Words.Lists](../../../aspose.words.lists/)
* assembly [Aspose.Words](../../../)
