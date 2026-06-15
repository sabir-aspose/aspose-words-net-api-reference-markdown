---
title: "TextEffect"
second_title: "Aspose.Words for .NET"
description: "Discover the Font TextEffect property to easily customize font animations, enhancing your designs with dynamic text effects for a captivating user experience."
type: docs
url: "/net/aspose.words/font/texteffect/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/texteffect/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:32+00:00"
---
## Font.TextEffect property {#fonttexteffect-property}

Gets or sets the font animation effect.

```csharp
public TextEffect TextEffect { get; set; }
```

## Examples {#examples}

Shows how to apply a visual effect to a run.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Size = 36;
builder.Font.TextEffect = TextEffect.SparkleText;

builder.Writeln("Text with a sparkle effect.");

// Older versions of Microsoft Word only support font animation effects.
doc.Save(ArtifactsDir + "Font.SparklingText.doc");
```

### See Also {#see-also}

* enum [TextEffect](../../texteffect/)
* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
