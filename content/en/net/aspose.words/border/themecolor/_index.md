---
title: "ThemeColor"
second_title: "Aspose.Words for .NET"
description: "Discover how to use the Border ThemeColor property to customize your color scheme and enhance your design with vibrant, tailored themes."
type: docs
url: "/net/aspose.words/border/themecolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words/border/themecolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:01:46+00:00"
---
## Border.ThemeColor property {#borderthemecolor-property}

Gets or sets the theme color in the applied color scheme that is associated with this Border object.

```csharp
public ThemeColor ThemeColor { get; set; }
```

## Examples {#examples}

Shows how to insert a paragraph with a top border.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Border topBorder = builder.ParagraphFormat.Borders.Top;
topBorder.LineWidth = 4.0d;
topBorder.LineStyle = LineStyle.DashSmallGap;
// Set ThemeColor only when LineWidth or LineStyle setted.
topBorder.ThemeColor = ThemeColor.Accent1;
topBorder.TintAndShade = 0.25d;

builder.Writeln("Text with a top border.");

doc.Save(ArtifactsDir + "Border.ParagraphTopBorder.docx");
```

### See Also {#see-also}

* enum [ThemeColor](../../../aspose.words.themes/themecolor/)
* class [Border](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
