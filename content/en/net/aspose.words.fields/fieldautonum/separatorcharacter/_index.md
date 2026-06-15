---
title: "SeparatorCharacter"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldAutoNum SeparatorCharacter property, easily customize your separator character for enhanced data formatting and improved usability."
type: docs
url: "/net/aspose.words.fields/fieldautonum/separatorcharacter/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldautonum/separatorcharacter/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:27:59+00:00"
---
## FieldAutoNum.SeparatorCharacter property {#fieldautonumseparatorcharacter-property}

Gets or sets the separator character to be used.

```csharp
public string SeparatorCharacter { get; set; }
```

## Examples {#examples}

Shows how to number paragraphs using autonum fields.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Each AUTONUM field displays the current value of a running count of AUTONUM fields,
// allowing us to automatically number items like a numbered list.
// This field will display a number "1.".
FieldAutoNum field = (FieldAutoNum)builder.InsertField(FieldType.FieldAutoNum, true);
builder.Writeln("\tParagraph 1.");

Assert.That(field.GetFieldCode(), Is.EqualTo(" AUTONUM "));

field = (FieldAutoNum)builder.InsertField(FieldType.FieldAutoNum, true);
builder.Writeln("\tParagraph 2.");

// The separator character, which appears in the field result immediately after the number,is a full stop by default.
// If we leave this property null, our second AUTONUM field will display "2." in the document.
Assert.That(field.SeparatorCharacter, Is.Null);

// We can set this property to apply the first character of its string as the new separator character.
// In this case, our AUTONUM field will now display "2:".
field.SeparatorCharacter = ":";

Assert.That(field.GetFieldCode(), Is.EqualTo(" AUTONUM  \\s :"));

doc.Save(ArtifactsDir + "Field.AUTONUM.docx");
```

### See Also {#see-also}

* class [FieldAutoNum](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
