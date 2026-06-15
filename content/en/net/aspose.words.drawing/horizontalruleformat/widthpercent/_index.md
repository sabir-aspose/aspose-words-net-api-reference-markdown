---
title: "WidthPercent"
second_title: "Aspose.Words for .NET"
description: "Discover the HorizontalRuleFormat WidthPercent property to easily customize your horizontal rule's length as a percentage of window width for better design control."
type: docs
url: "/net/aspose.words.drawing/horizontalruleformat/widthpercent/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/horizontalruleformat/widthpercent/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:37+00:00"
---
## HorizontalRuleFormat.WidthPercent property {#horizontalruleformatwidthpercent-property}

Gets or sets the length of the specified horizontal rule expressed as a percentage of the window width.

```csharp
public double WidthPercent { get; set; }
```

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | Throws when argument was out of the range of valid values. |

## Remarks {#remarks}

Valid values ​​range from 1 to 100 inclusive.

The default value is 100.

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
