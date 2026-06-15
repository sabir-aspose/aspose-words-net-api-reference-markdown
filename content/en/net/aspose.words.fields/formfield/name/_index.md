---
title: "Name"
second_title: "Aspose.Words for .NET"
description: "Discover how to easily manage the FormField Name property to customize and optimize your forms for better user engagement and data collection."
type: docs
url: "/net/aspose.words.fields/formfield/name/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/formfield/name/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:36:30+00:00"
---
## FormField.Name property {#formfieldname-property}

Gets or sets the form field name.

```csharp
public string Name { get; set; }
```

## Remarks {#remarks}

Microsoft Word allows strings with at most 20 characters.

## Examples {#examples}

Shows how to insert a combo box.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("Please select a fruit: ");

// Insert a combo box which will allow a user to choose an option from a collection of strings.
FormField comboBox = builder.InsertComboBox("MyComboBox", new[] { "Apple", "Banana", "Cherry" }, 0);

Assert.That(comboBox.Name, Is.EqualTo("MyComboBox"));
Assert.That(comboBox.Type, Is.EqualTo(FieldType.FieldFormDropDown));
Assert.That(comboBox.Result, Is.EqualTo("Apple"));

// The form field will appear in the form of a "select" html tag.
doc.Save(ArtifactsDir + "FormFields.Create.html");
```

### See Also {#see-also}

* class [FormField](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
