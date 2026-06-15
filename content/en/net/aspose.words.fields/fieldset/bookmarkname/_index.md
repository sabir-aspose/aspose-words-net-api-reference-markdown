---
title: "BookmarkName"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldSet BookmarkName property to easily manage and customize your bookmarks. Enhance your application's navigation with this key feature!"
type: docs
url: "/net/aspose.words.fields/fieldset/bookmarkname/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldset/bookmarkname/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:34:45+00:00"
---
## FieldSet.BookmarkName property {#fieldsetbookmarkname-property}

Gets or sets the name of the bookmark.

```csharp
public string BookmarkName { get; set; }
```

## Examples {#examples}

Shows how to create bookmarked text with a SET field, and then display it in the document using a REF field.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Name bookmarked text with a SET field. 
// This field refers to the "bookmark" not a bookmark structure that appears within the text, but a named variable.
FieldSet fieldSet = (FieldSet)builder.InsertField(FieldType.FieldSet, false);
fieldSet.BookmarkName = "MyBookmark";
fieldSet.BookmarkText = "Hello world!";
fieldSet.Update();

Assert.That(fieldSet.GetFieldCode(), Is.EqualTo(" SET  MyBookmark \"Hello world!\""));

// Refer to the bookmark by name in a REF field and display its contents.
FieldRef fieldRef = (FieldRef)builder.InsertField(FieldType.FieldRef, true);
fieldRef.BookmarkName = "MyBookmark";
fieldRef.Update();

Assert.That(fieldRef.GetFieldCode(), Is.EqualTo(" REF  MyBookmark"));
Assert.That(fieldRef.Result, Is.EqualTo("Hello world!"));

doc.Save(ArtifactsDir + "Field.SET.REF.docx");
```

### See Also {#see-also}

* class [FieldSet](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
