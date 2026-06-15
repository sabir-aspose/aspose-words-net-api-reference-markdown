---
title: "BackThemeColor"
second_title: "Aspose.Words for .NET"
description: "Customize your design with the BackThemeColor property. Easily set a ThemeColor object to enhance your background fill and elevate your user experience."
type: docs
url: "/net/aspose.words.drawing/fill/backthemecolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/fill/backthemecolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:49+00:00"
---
## Fill.BackThemeColor property {#fillbackthemecolor-property}

Gets or sets a ThemeColor object that represents the background color for the fill.

```csharp
public ThemeColor BackThemeColor { get; set; }
```

## Examples {#examples}

Shows how to set theme color for foreground/background shape color.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertShape(ShapeType.RoundRectangle, 80, 80);

Fill fill = shape.Fill;
fill.ForeThemeColor = ThemeColor.Dark1;
fill.BackThemeColor = ThemeColor.Background2;

// Note: do not use "BackThemeColor" and "BackTintAndShade" for font fill.
if (fill.BackTintAndShade == 0)
    fill.BackTintAndShade = 0.2;

doc.Save(ArtifactsDir + "Shape.FillThemeColor.docx");
```

### See Also {#see-also}

* enum [ThemeColor](../../../aspose.words.themes/themecolor/)
* class [Fill](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
