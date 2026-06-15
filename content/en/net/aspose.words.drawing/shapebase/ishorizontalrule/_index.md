---
title: "IsHorizontalRule"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase IsHorizontalRule property, easily identify horizontal rules in your designs for improved layout and styling efficiency."
type: docs
url: "/net/aspose.words.drawing/shapebase/ishorizontalrule/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/ishorizontalrule/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:29+00:00"
---
## ShapeBase.IsHorizontalRule property {#shapebaseishorizontalrule-property}

Returns `true` if this shape is a horizontal rule.

```csharp
public bool IsHorizontalRule { get; }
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

* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
