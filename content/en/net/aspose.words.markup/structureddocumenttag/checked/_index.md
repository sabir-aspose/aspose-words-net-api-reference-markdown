---
title: "Checked"
second_title: "Aspose.Words for .NET"
description: "Manage Checkbox SDT with the StructuredDocumentTag Checked property. Easily get/set its state\u2014default is false. Enhance document interactivity today!"
type: docs
url: "/net/aspose.words.markup/structureddocumenttag/checked/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttag/checked/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:27+00:00"
---
## StructuredDocumentTag.Checked property {#structureddocumenttagchecked-property}

Gets/Sets current state of the Checkbox **SDT**. Default value for this property is `false`.

```csharp
public bool Checked { get; set; }
```

## Remarks {#remarks}

Accessing this property will only work for Checkbox SDT types.

For all other SDT types exception will occur.

## Examples {#examples}

Show how to create a structured document tag in the form of a check box.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

StructuredDocumentTag sdtCheckBox =
    new StructuredDocumentTag(doc, SdtType.Checkbox, MarkupLevel.Inline) { Checked = true };

// We can set the symbols used to represent the checked/unchecked state of a checkbox content control.
sdtCheckBox.SetCheckedSymbol(0x00A9, "Times New Roman");
sdtCheckBox.SetUncheckedSymbol(0x00AE, "Times New Roman");

builder.InsertNode(sdtCheckBox);

doc.Save(ArtifactsDir + "StructuredDocumentTag.CheckBox.docx");
```

### See Also {#see-also}

* class [StructuredDocumentTag](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
