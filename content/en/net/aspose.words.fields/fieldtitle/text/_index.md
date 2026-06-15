---
title: "Text"
second_title: "Aspose.Words for .NET"
description: "Manage your FieldTitle Text property effortlessly. Easily get or set title text for enhanced clarity and user experience in your application."
type: docs
url: "/net/aspose.words.fields/fieldtitle/text/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldtitle/text/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:35:32+00:00"
---
## FieldTitle.Text property {#fieldtitletext-property}

Gets or sets the text of the title.

```csharp
public string Text { get; set; }
```

## Examples {#examples}

Shows how to use the TITLE field.

```csharp
Document doc = new Document();

// Set a value for the "Title" built-in document property. 
doc.BuiltInDocumentProperties.Title = "My Title";

// We can use the TITLE field to display the value of this property in the document.
DocumentBuilder builder = new DocumentBuilder(doc);
FieldTitle field = (FieldTitle)builder.InsertField(FieldType.FieldTitle, false);
field.Update();

Assert.That(field.GetFieldCode(), Is.EqualTo(" TITLE "));
Assert.That(field.Result, Is.EqualTo("My Title"));

// Setting a value for the field's Text property,
// and then updating the field will also overwrite the corresponding built-in property with the new value.
builder.Writeln();
field = (FieldTitle)builder.InsertField(FieldType.FieldTitle, false);
field.Text = "My New Title";
field.Update();

Assert.That(field.GetFieldCode(), Is.EqualTo(" TITLE  \"My New Title\""));
Assert.That(field.Result, Is.EqualTo("My New Title"));
Assert.That(doc.BuiltInDocumentProperties.Title, Is.EqualTo("My New Title"));

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.TITLE.docx");
```

### See Also {#see-also}

* class [FieldTitle](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
