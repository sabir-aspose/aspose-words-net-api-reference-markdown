---
title: "BackThemeColor"
second_title: "Aspose.Words for .NET"
description: "Customize your design with the Stroke BackThemeColor property. Easily set a ThemeColor for your stroke background to enhance visual appeal."
type: docs
url: "/net/aspose.words.drawing/stroke/backthemecolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/stroke/backthemecolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:24:38+00:00"
---
## Stroke.BackThemeColor property {#strokebackthemecolor-property}

Gets or sets a ThemeColor object that represents the stroke background color.

```csharp
public ThemeColor BackThemeColor { get; set; }
```

## Examples {#examples}

Shows how to set back theme color and tint and shade.

```csharp
Document doc = new Document(MyDir + "Stroke gradient outline.docx");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
Stroke stroke = shape.Stroke;
stroke.BackThemeColor = ThemeColor.Dark2;
stroke.BackTintAndShade = 0.2d;

doc.Save(ArtifactsDir + "Shape.StrokeBackThemeColors.docx");
```

### See Also {#see-also}

* enum [ThemeColor](../../../aspose.words.themes/themecolor/)
* class [Stroke](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
