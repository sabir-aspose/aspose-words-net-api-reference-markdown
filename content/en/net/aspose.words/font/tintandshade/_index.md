---
title: "TintAndShade"
second_title: "Aspose.Words for .NET"
description: "Discover the Font TintAndShade property to easily adjust colors! Lighten or darken shades for vibrant designs. Enhance your projects effortlessly!"
type: docs
url: "/net/aspose.words/font/tintandshade/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/tintandshade/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:38+00:00"
---
## Font.TintAndShade property {#fonttintandshade-property}

Gets or sets a double value that lightens or darkens a color.

```csharp
public double TintAndShade { get; set; }
```

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | Throw if set this property to a value less than -1 or more than 1. |
| InvalidOperationException | Throw if set this property for [`Font`](../) object with non-theme colors. |

## Remarks {#remarks}

The allowed values are in range from -1 (darkest) to 1 (lightest) for this property.

Zero (0) is neutral.

## Examples {#examples}

Shows how to create and use themed style.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Writeln();

// Create some style with theme font properties.
Style style = doc.Styles.Add(StyleType.Paragraph, "ThemedStyle");
style.Font.ThemeFont = ThemeFont.Major;
style.Font.ThemeColor = ThemeColor.Accent5;
style.Font.TintAndShade = 0.3;

builder.ParagraphFormat.StyleName = "ThemedStyle";
builder.Writeln("Text with themed style");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
