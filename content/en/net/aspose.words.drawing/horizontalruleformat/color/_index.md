---
title: "Color"
second_title: "Aspose.Words for .NET"
description: "Discover the HorizontalRuleFormat Color property to customize your design. Easily set or get the brush color for a stunning horizontal rule effect!"
type: docs
url: "/net/aspose.words.drawing/horizontalruleformat/color/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/horizontalruleformat/color/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:35+00:00"
---
## HorizontalRuleFormat.Color property {#horizontalruleformatcolor-property}

Gets or sets the brush color that fills the horizontal rule.

```csharp
public Color Color { get; set; }
```

## Remarks {#remarks}

This is a shortcut to the [`Color`](../../fill/color/) property.

The default value is Gray.

## Examples {#examples}

Shows how to insert a horizontal rule shape, and customize its formatting.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
Shape shape = builder.InsertHorizontalRule();

HorizontalRuleFormat horizontalRuleFormat = shape.HorizontalRuleFormat;
horizontalRuleFormat.Alignment = HorizontalRuleAlignment.Center;
horizontalRuleFormat.WidthPercent = 70;
horizontalRuleFormat.Height = 3;
horizontalRuleFormat.Color = Color.Blue;
horizontalRuleFormat.NoShade = true;

Assert.That(shape.IsHorizontalRule, Is.True);
Assert.That(shape.HorizontalRuleFormat.NoShade, Is.True);
```

### See Also {#see-also}

* class [HorizontalRuleFormat](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
