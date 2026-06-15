---
title: "HorizontalRuleFormat"
second_title: "Aspose.Words for .NET"
description: "Access and customize the HorizontalRuleFormat properties for enhanced design flexibility. Optimize your shapes with tailored settings for unique results."
type: docs
url: "/net/aspose.words.drawing/shape/horizontalruleformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shape/horizontalruleformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:22:49+00:00"
---
## Shape.HorizontalRuleFormat property {#shapehorizontalruleformat-property}

Provides access to the properties of the horizontal rule shape. For a shape that is not a horizontal rule, returns `null`.

```csharp
public HorizontalRuleFormat HorizontalRuleFormat { get; }
```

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

* class [HorizontalRuleFormat](../../horizontalruleformat/)
* class [Shape](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
