---
title: "GetField"
second_title: "Aspose.Words for .NET"
description: "Discover the GetField method in FieldChar, effortlessly retrieve fields for optimal data management and enhanced performance in your applications."
type: docs
url: "/net/aspose.words.fields/fieldchar/getfield/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldchar/getfield/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:28:45+00:00"
---
## FieldChar.GetField method {#fieldchargetfield-method}

Returns a field for the field char.

```csharp
public Field GetField()
```

### Return Value {#return-value}

A field for the field char.

## Remarks {#remarks}

A new [`Field`](../../field/) object is created each time the method is called.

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

* class [Field](../../field/)
* class [FieldChar](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
