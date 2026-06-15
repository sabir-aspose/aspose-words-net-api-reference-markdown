---
title: "TemplateName"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldOptions TemplateName property to easily manage your document's template file name for enhanced organization and efficiency."
type: docs
url: "/net/aspose.words.fields/fieldoptions/templatename/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldoptions/templatename/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:33:55+00:00"
---
## FieldOptions.TemplateName property {#fieldoptionstemplatename-property}

Gets or sets the file name of the template used by the document.

```csharp
public string TemplateName { get; set; }
```

## Remarks {#remarks}

This property is used by the [`FieldTemplate`](../../fieldtemplate/) field if the [`AttachedTemplate`](../../../aspose.words/document/attachedtemplate/) property is empty.

If this property is empty, the default template file name `Normal.dotm` is used.

## Examples {#examples}

Shows how to use a TEMPLATE field to display the local file system location of a document’s template.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// We can set a template name using by the fields. This property is used when the "doc.AttachedTemplate" is empty.
// If this property is empty the default template file name "Normal.dotm" is used.
doc.FieldOptions.TemplateName = string.Empty;

FieldTemplate field = (FieldTemplate)builder.InsertField(FieldType.FieldTemplate, false);
Assert.That(field.GetFieldCode(), Is.EqualTo(" TEMPLATE "));

builder.Writeln();
field = (FieldTemplate)builder.InsertField(FieldType.FieldTemplate, false);
field.IncludeFullPath = true;

Assert.That(field.GetFieldCode(), Is.EqualTo(" TEMPLATE  \\p"));

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.TEMPLATE.docx");
```

### See Also {#see-also}

* class [FieldOptions](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
