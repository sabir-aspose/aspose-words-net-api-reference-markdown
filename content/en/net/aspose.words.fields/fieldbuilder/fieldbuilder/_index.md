---
title: "FieldBuilder"
second_title: "Aspose.Words for .NET"
description: "Discover FieldBuilder, the powerful tool for effortlessly creating and managing fields in your projects. Streamline your workflow today!"
type: docs
url: "/net/aspose.words.fields/fieldbuilder/fieldbuilder/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldbuilder/fieldbuilder/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:28:43+00:00"
---
## FieldBuilder constructor {#fieldbuilder-constructor}

Initializes an instance of the [`FieldBuilder`](../) class.

```csharp
public FieldBuilder(FieldType fieldType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldType | FieldType | The type of the field to build. |

## Examples {#examples}

Shows how to create and insert a field using a field builder.

```csharp
Document doc = new Document();

// A convenient way of adding text content to a document is with a document builder.
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Write(" Hello world! This text is one Run, which is an inline node.");

// Fields have their builder, which we can use to construct a field code piece by piece.
// In this case, we will construct a BARCODE field representing a US postal code,
// and then insert it in front of a Run.
FieldBuilder fieldBuilder = new FieldBuilder(FieldType.FieldBarcode);
fieldBuilder.AddArgument("90210");
fieldBuilder.AddSwitch("\\f", "A");
fieldBuilder.AddSwitch("\\u");

fieldBuilder.BuildAndInsert(doc.FirstSection.Body.FirstParagraph.Runs[0]);

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.CreateWithFieldBuilder.docx");
```

### See Also {#see-also}

* enum [FieldType](../../fieldtype/)
* class [FieldBuilder](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
