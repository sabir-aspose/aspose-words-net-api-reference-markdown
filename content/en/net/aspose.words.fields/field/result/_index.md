---
title: "Result"
second_title: "Aspose.Words for .NET"
description: "Manage Field Result properties effortlessly. Access or modify text between field separators for streamlined data handling and enhanced efficiency."
type: docs
url: "/net/aspose.words.fields/field/result/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/field/result/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:27:04+00:00"
---
## Field.Result property {#fieldresult-property}

Gets or sets text that is between the field separator and field end.

```csharp
public string Result { get; set; }
```

## Examples {#examples}

Shows how to insert a field into a document using a field code.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Field field = builder.InsertField("DATE \\@ \"dddd, MMMM dd, yyyy\"");

Assert.That(field.Type, Is.EqualTo(FieldType.FieldDate));
Assert.That(field.GetFieldCode(), Is.EqualTo("DATE \\@ \"dddd, MMMM dd, yyyy\""));

// This overload of the InsertField method automatically updates inserted fields.
Assert.That((DateTime.Today - DateTime.Parse(field.Result)).Days <= 1, Is.True);
```

### See Also {#see-also}

* class [Field](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
