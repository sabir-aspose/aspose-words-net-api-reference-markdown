---
title: "ForeThemeColor"
second_title: "Aspose.Words for .NET"
description: "Manage your stroke's foreground color effortlessly with the Stroke ForeThemeColor property. Customize your designs with vibrant theme colors!"
type: docs
url: "/net/aspose.words.drawing/stroke/forethemecolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/stroke/forethemecolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:24:56+00:00"
---
## Stroke.ForeThemeColor property {#strokeforethemecolor-property}

Gets or sets a ThemeColor object that represents the stroke foreground color.

```csharp
public ThemeColor ForeThemeColor { get; set; }
```

## Examples {#examples}

Shows how to set fore theme color and tint and shade.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertShape(ShapeType.TextBox, 100, 40);
Stroke stroke = shape.Stroke;
stroke.ForeThemeColor = ThemeColor.Dark1;
stroke.ForeTintAndShade = 0.5;

doc.Save(ArtifactsDir + "Shape.StrokeForeThemeColors.docx");
```

### See Also {#see-also}

* enum [ThemeColor](../../../aspose.words.themes/themecolor/)
* class [Stroke](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
