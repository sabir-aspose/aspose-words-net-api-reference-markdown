---
title: "NewValue"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldInfo NewValue property, easily manage optional values to enhance your data updates and streamline your coding experience."
type: docs
url: "/net/aspose.words.fields/fieldinfo/newvalue/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldinfo/newvalue/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:32:24+00:00"
---
## FieldInfo.NewValue property {#fieldinfonewvalue-property}

Gets or sets an optional value that updates the property.

```csharp
public string NewValue { get; set; }
```

## Examples {#examples}

Shows how to work with INFO fields.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Set a value for the "Comments" built-in property and then insert an INFO field to display that property's value.
doc.BuiltInDocumentProperties.Comments = "My comment";
FieldInfo field = (FieldInfo)builder.InsertField(FieldType.FieldInfo, true);
field.InfoType = "Comments";
field.Update();

Assert.That(field.GetFieldCode(), Is.EqualTo(" INFO  Comments"));
Assert.That(field.Result, Is.EqualTo("My comment"));

builder.Writeln();

// Setting a value for the field's NewValue property and updating
// the field will also overwrite the corresponding built-in property with the new value.
field = (FieldInfo)builder.InsertField(FieldType.FieldInfo, true);
field.InfoType = "Comments";
field.NewValue = "New comment";
field.Update();

Assert.That(field.GetFieldCode(), Is.EqualTo(" INFO  Comments \"New comment\""));
Assert.That(field.Result, Is.EqualTo("New comment"));
Assert.That(doc.BuiltInDocumentProperties.Comments, Is.EqualTo("New comment"));

doc.Save(ArtifactsDir + "Field.INFO.docx");
```

### See Also {#see-also}

* class [FieldInfo](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
