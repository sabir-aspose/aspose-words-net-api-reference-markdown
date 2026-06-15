---
title: "FieldType"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldChar FieldType property, which reveals the field's type, enhancing your data management and programming efficiency. Learn more now!"
type: docs
url: "/net/aspose.words.fields/fieldchar/fieldtype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldchar/fieldtype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:28:44+00:00"
---
## FieldChar.FieldType property {#fieldcharfieldtype-property}

Returns the type of the field.

```csharp
public FieldType FieldType { get; }
```

## Examples {#examples}

Shows how to work with a FieldStart node.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

FieldDate field = (FieldDate)builder.InsertField(FieldType.FieldDate, true);
field.Format.DateTimeFormat = "dddd, MMMM dd, yyyy";
field.Update();

FieldChar fieldStart = field.Start;

Assert.That(fieldStart.FieldType, Is.EqualTo(FieldType.FieldDate));
Assert.That(fieldStart.IsDirty, Is.EqualTo(false));
Assert.That(fieldStart.IsLocked, Is.EqualTo(false));

// Retrieve the facade object which represents the field in the document.
field = (FieldDate)fieldStart.GetField();

Assert.That(field.IsLocked, Is.EqualTo(false));
Assert.That(field.GetFieldCode(), Is.EqualTo(" DATE  \\@ \"dddd, MMMM dd, yyyy\""));

// Update the field to show the current date.
field.Update();
```

### See Also {#see-also}

* enum [FieldType](../../fieldtype/)
* class [FieldChar](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
