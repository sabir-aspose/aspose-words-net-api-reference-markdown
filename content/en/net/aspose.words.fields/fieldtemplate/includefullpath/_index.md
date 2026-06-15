---
title: "IncludeFullPath"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldTemplate IncludeFullPath property to easily manage full file path inclusion, enhancing your project's efficiency and organization."
type: docs
url: "/net/aspose.words.fields/fieldtemplate/includefullpath/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldtemplate/includefullpath/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:35:29+00:00"
---
## FieldTemplate.IncludeFullPath property {#fieldtemplateincludefullpath-property}

Gets or sets whether to include the full file path name.

```csharp
public bool IncludeFullPath { get; set; }
```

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

* class [FieldTemplate](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
