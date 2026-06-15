---
title: "AllowOverlap"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase AllowOverlap property, control shape interactions by enabling or disabling overlap with other shapes for enhanced design flexibility."
type: docs
url: "/net/aspose.words.drawing/shapebase/allowoverlap/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/allowoverlap/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:03+00:00"
---
## ShapeBase.AllowOverlap property {#shapebaseallowoverlap-property}

Gets or sets a value that specifies whether this shape can overlap other shapes.

```csharp
public bool AllowOverlap { get; set; }
```

## Remarks {#remarks}

This property affects behavior of the shape in Microsoft Word. Aspose.Words ignores the value of this property.

This property is applicable only to top level shapes.

The default value is `true`.

## Examples {#examples}

Shows how to work with floating tables properties.

```csharp
Document doc = new Document(MyDir + "Table wrapped by text.docx");

Table table = doc.FirstSection.Body.Tables[0];

if (table.TextWrapping == TextWrapping.Around)
{
    Assert.That(table.HorizontalAnchor, Is.EqualTo(RelativeHorizontalPosition.Margin));
    Assert.That(table.VerticalAnchor, Is.EqualTo(RelativeVerticalPosition.Paragraph));
    Assert.That(table.AllowOverlap, Is.EqualTo(false));

    // Only Margin, Page, Column available in RelativeHorizontalPosition for HorizontalAnchor setter.
    // The ArgumentException will be thrown for any other values.
    table.HorizontalAnchor = RelativeHorizontalPosition.Column;

    // Only Margin, Page, Paragraph available in RelativeVerticalPosition for VerticalAnchor setter.
    // The ArgumentException will be thrown for any other values.
    table.VerticalAnchor = RelativeVerticalPosition.Page;
}
```

### See Also {#see-also}

* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
