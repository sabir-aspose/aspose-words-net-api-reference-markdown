---
title: "BuildingBlockCategory"
second_title: "Aspose.Words for .NET"
description: "Discover the StructuredDocumentTag BuildingBlockCategory property, essential for defining building block categories in SDT nodes. Enhance your document structure!"
type: docs
url: "/net/aspose.words.markup/structureddocumenttag/buildingblockcategory/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttag/buildingblockcategory/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:24+00:00"
---
## StructuredDocumentTag.BuildingBlockCategory property {#structureddocumenttagbuildingblockcategory-property}

Specifies category of building block for this **SDT** node. Can not be `null`.

```csharp
public string BuildingBlockCategory { get; set; }
```

## Remarks {#remarks}

Accessing this property will only work for BuildingBlockGallery and DocPartObj SDT types. It is read-only for **SDT** of the document part type.

For all other SDT types exception will occur.

## Examples {#examples}

Shows how to insert a structured document tag as a building block, and set its category and gallery.

```csharp
Document doc = new Document();

StructuredDocumentTag buildingBlockSdt =
    new StructuredDocumentTag(doc, SdtType.BuildingBlockGallery, MarkupLevel.Block)
    {
        BuildingBlockCategory = "Built-in",
        BuildingBlockGallery = "Table of Contents"
    };

doc.FirstSection.Body.AppendChild(buildingBlockSdt);

doc.Save(ArtifactsDir + "StructuredDocumentTag.BuildingBlockCategories.docx");
```

### See Also {#see-also}

* class [StructuredDocumentTag](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
