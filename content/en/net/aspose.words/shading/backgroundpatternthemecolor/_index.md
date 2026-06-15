---
title: "BackgroundPatternThemeColor"
second_title: "Aspose.Words for .NET"
description: "Discover how to customize the Shading BackgroundPatternThemeColor property to enhance your design with unique background patterns and color schemes."
type: docs
url: "/net/aspose.words/shading/backgroundpatternthemecolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words/shading/backgroundpatternthemecolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:21+00:00"
---
## Shading.BackgroundPatternThemeColor property {#shadingbackgroundpatternthemecolor-property}

Gets or sets the background pattern theme color in the applied color scheme that is associated with this [`Shading`](../) object.

```csharp
public ThemeColor BackgroundPatternThemeColor { get; set; }
```

## Examples {#examples}

Shows how to set foreground and background colors for shading texture.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shading shading = doc.FirstSection.Body.FirstParagraph.ParagraphFormat.Shading;
shading.Texture = TextureIndex.Texture12Pt5Percent;
shading.ForegroundPatternThemeColor = ThemeColor.Dark1;
shading.BackgroundPatternThemeColor = ThemeColor.Dark2;

shading.ForegroundTintAndShade = 0.5;
shading.BackgroundTintAndShade = -0.2;

builder.Font.Border.Color = Color.Green;
builder.Font.Border.LineWidth = 2.5d;
builder.Font.Border.LineStyle = LineStyle.DashDotStroker;

builder.Writeln("Foreground and background pattern colors for shading texture.");

doc.Save(ArtifactsDir + "Font.ForegroundAndBackground.docx");
```

### See Also {#see-also}

* enum [ThemeColor](../../../aspose.words.themes/themecolor/)
* class [Shading](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
