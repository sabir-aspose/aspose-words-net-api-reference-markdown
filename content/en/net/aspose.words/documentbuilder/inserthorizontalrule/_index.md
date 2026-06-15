---
title: "InsertHorizontalRule"
second_title: "Aspose.Words for .NET"
description: "Enhance your documents with the DocumentBuilder InsertHorizontalRule method, effortlessly adding stylish horizontal lines for better organization and visual appeal."
type: docs
url: "/net/aspose.words/documentbuilder/inserthorizontalrule/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbuilder/inserthorizontalrule/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:05:55+00:00"
---
## DocumentBuilder.InsertHorizontalRule method {#documentbuilderinserthorizontalrule-method}

Inserts a horizontal rule shape into the document.

```csharp
public Shape InsertHorizontalRule()
```

### Return Value {#return-value}

The shape that is a horizontal rule.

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

* class [Shape](../../../aspose.words.drawing/shape/)
* class [DocumentBuilder](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
