---
title: "InsertStructuredDocumentTag"
second_title: "Aspose.Words for .NET"
description: "Effortlessly enhance your documents with the DocumentBuilder InsertStructuredDocumentTag method. Easily add structured document tags for better organization!"
type: docs
url: "/net/aspose.words/documentbuilder/insertstructureddocumenttag/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbuilder/insertstructureddocumenttag/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:06:05+00:00"
---
## DocumentBuilder.InsertStructuredDocumentTag method {#documentbuilderinsertstructureddocumenttag-method}

Inserts a [`StructuredDocumentTag`](../../../aspose.words.markup/structureddocumenttag/) into the document.

```csharp
public StructuredDocumentTag InsertStructuredDocumentTag(SdtType type)
```

### Return Value {#return-value}

The [`StructuredDocumentTag`](../../../aspose.words.markup/structureddocumenttag/) node that was just inserted.

## Examples {#examples}

Shows how to simply insert structured document tag.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");
DocumentBuilder builder = new DocumentBuilder(doc);

builder.MoveTo(doc.FirstSection.Body.Paragraphs[3]);
// Note, that only following StructuredDocumentTag types are allowed for insertion:
// SdtType.PlainText, SdtType.RichText, SdtType.Checkbox, SdtType.DropDownList,
// SdtType.ComboBox, SdtType.Picture, SdtType.Date.
// Markup level of inserted StructuredDocumentTag will be detected automatically and depends on position being inserted at.
// Added StructuredDocumentTag will inherit paragraph and font formatting from cursor position.
StructuredDocumentTag sdtPlain = builder.InsertStructuredDocumentTag(SdtType.PlainText);

doc.Save(ArtifactsDir + "StructuredDocumentTag.InsertStructuredDocumentTag.docx");
```

### See Also {#see-also}

* class [StructuredDocumentTag](../../../aspose.words.markup/structureddocumenttag/)
* enum [SdtType](../../../aspose.words.markup/sdttype/)
* class [DocumentBuilder](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
