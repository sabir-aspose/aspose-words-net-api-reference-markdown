---
title: "StructuredDocumentTag"
second_title: "Aspose.Words for .NET"
description: "Create powerful structured documents effortlessly with the StructuredDocumentTag constructor. Initialize new instances for enhanced organization and clarity."
type: docs
url: "/net/aspose.words.markup/structureddocumenttag/structureddocumenttag/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttag/structureddocumenttag/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:45+00:00"
---
## StructuredDocumentTag constructor {#structureddocumenttag-constructor}

Initializes a new instance of the **Structured document tag** class.

```csharp
public StructuredDocumentTag(DocumentBase doc, SdtType type, MarkupLevel level)
```

| Parameter | Type | Description |
| --- | --- | --- |
| doc | DocumentBase | The owner document. |
| type | SdtType | Type of SDT node. |
| level | MarkupLevel | Level of SDT node within the document. |

## Remarks {#remarks}

The following types of SDT can be created:

* Checkbox
* DropDownList
* ComboBox
* Date
* BuildingBlockGallery
* Group
* Picture
* RichText
* PlainText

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

* class [DocumentBase](../../../aspose.words/documentbase/)
* enum [SdtType](../../sdttype/)
* enum [MarkupLevel](../../markuplevel/)
* class [StructuredDocumentTag](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
