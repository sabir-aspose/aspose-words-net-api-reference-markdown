---
title: "Subject"
second_title: "Aspose.Words for .NET"
description: "Discover how to efficiently manage the BuiltInDocumentProperties Subject property to easily set or retrieve your document's subject for better organization."
type: docs
url: "/net/aspose.words.properties/builtindocumentproperties/subject/"
source_url: "https://reference.aspose.com/words/net/aspose.words.properties/builtindocumentproperties/subject/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:29+00:00"
---
## BuiltInDocumentProperties.Subject property {#builtindocumentpropertiessubject-property}

Gets or sets the subject of the document.

```csharp
public string Subject { get; set; }
```

## Examples {#examples}

Shows how to work with built-in document properties in the “Description” category.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
BuiltInDocumentProperties properties = doc.BuiltInDocumentProperties;

// Below are four built-in document properties that have fields that can display their values in the document body.
// 1 -  "Author" property, which we can display using an AUTHOR field:
properties.Author = "John Doe";
builder.Write("Author:\t");
builder.InsertField(FieldType.FieldAuthor, true);

// 2 -  "Title" property, which we can display using a TITLE field:
properties.Title = "John's Document";
builder.Write("\nDoc title:\t");
builder.InsertField(FieldType.FieldTitle, true);

// 3 -  "Subject" property, which we can display using a SUBJECT field:
properties.Subject = "My subject";
builder.Write("\nSubject:\t");
builder.InsertField(FieldType.FieldSubject, true);

// 4 -  "Comments" property, which we can display using a COMMENTS field:
properties.Comments = $"This is {properties.Author}'s document about {properties.Subject}";
builder.Write("\nComments:\t\"");
builder.InsertField(FieldType.FieldComments, true);
builder.Write("\"");

// The "Category" built-in property does not have a field that can display its value.
properties.Category = "My category";

// We can set multiple keywords for a document by separating the string value of the "Keywords" property with semicolons.
properties.Keywords = "Tag 1; Tag 2; Tag 3";

// We can right-click this document in Windows Explorer and find these properties in "Properties" -> "Details".
// The "Author" built-in property is in the "Origin" group, and the others are in the "Description" group.
doc.Save(ArtifactsDir + "DocumentProperties.Description.docx");
```

### See Also {#see-also}

* class [BuiltInDocumentProperties](../)
* namespace [Aspose.Words.Properties](../../../aspose.words.properties/)
* assembly [Aspose.Words](../../../)
