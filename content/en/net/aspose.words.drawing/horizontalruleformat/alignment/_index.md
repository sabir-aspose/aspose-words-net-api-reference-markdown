---
title: "Alignment"
second_title: "Aspose.Words for .NET"
description: "Discover the HorizontalRuleFormat Alignment property to easily customize the alignment of horizontal rules for enhanced design flexibility."
type: docs
url: "/net/aspose.words.drawing/horizontalruleformat/alignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/horizontalruleformat/alignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:34+00:00"
---
## HorizontalRuleFormat.Alignment property {#horizontalruleformatalignment-property}

Gets or sets the alignment of the horizontal rule.

```csharp
public HorizontalRuleAlignment Alignment { get; set; }
```

## Remarks {#remarks}

The default value is Left.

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

* enum [HorizontalRuleAlignment](../../horizontalrulealignment/)
* class [HorizontalRuleFormat](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
