---
title: "CaptionlessTableOfFiguresLabel"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldToc CaptionlessTableOfFiguresLabel property to customize your table of figures. Easily manage sequence identifiers without captions!"
type: docs
url: "/net/aspose.words.fields/fieldtoc/captionlesstableoffigureslabel/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldtoc/captionlesstableoffigureslabel/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:35:44+00:00"
---
## FieldToc.CaptionlessTableOfFiguresLabel property {#fieldtoccaptionlesstableoffigureslabel-property}

Gets or sets the name of the sequence identifier used when building a table of figures that does not include caption’s label and number.

```csharp
public string CaptionlessTableOfFiguresLabel { get; set; }
```

## Examples {#examples}

Shows how to set the name of the sequence identifier.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

FieldToc fieldToc = (FieldToc)builder.InsertField(FieldType.FieldTOC, true);
fieldToc.CaptionlessTableOfFiguresLabel = "Test";

Assert.That(fieldToc.GetFieldCode(), Is.EqualTo(" TOC  \\a Test"));
```

### See Also {#see-also}

* class [FieldToc](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
