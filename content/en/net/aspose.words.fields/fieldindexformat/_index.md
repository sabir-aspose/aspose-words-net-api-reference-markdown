---
title: "FieldIndexFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.FieldIndexFormat enum for customizable FieldIndex formatting in your documents. Enhance your document's structure effortlessly!"
type: docs
url: "/net/aspose.words.fields/fieldindexformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldindexformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:32:21+00:00"
---
## FieldIndexFormat enumeration {#fieldindexformat-enumeration}

Specifies the formatting for the [`FieldIndex`](../fieldindex/) fields in a document.

```csharp
public enum FieldIndexFormat
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Template | `0` | From template. |
| Classic | `1` | Classic. |
| Fancy | `2` | Fancy. |
| Modern | `3` | Modern. |
| Bulleted | `4` | Bulleted. |
| Formal | `5` | Formal. |
| Simple | `6` | Simple. |

## Examples {#examples}

Shows how to formatting FieldIndex fields.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Write("A");
builder.InsertBreak(BreakType.LineBreak);
builder.InsertField("XE \"A\"");
builder.Write("B");

builder.InsertField(" INDEX \\e \" · \" \\h \"A\" \\c \"2\" \\z \"1033\"", null);

doc.FieldOptions.FieldIndexFormat = FieldIndexFormat.Fancy;
doc.UpdateFields();

doc.Save(ArtifactsDir + "Field.SetFieldIndexFormat.docx");
```

### See Also {#see-also}

* namespace [Aspose.Words.Fields](../../aspose.words.fields/)
* assembly [Aspose.Words](../../)
