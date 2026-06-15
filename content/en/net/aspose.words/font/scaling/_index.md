---
title: "Scaling"
second_title: "Aspose.Words for .NET"
description: "Discover the Font Scaling property to adjust character width in percent, enhancing text readability and design flexibility for your projects."
type: docs
url: "/net/aspose.words/font/scaling/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/scaling/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:20+00:00"
---
## Font.Scaling property {#fontscaling-property}

Gets or sets character width scaling in percent.

```csharp
public int Scaling { get; set; }
```

## Examples {#examples}

Shows how to set horizontal scaling and spacing for characters.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Add run of text and increase character width to 150%.
builder.Font.Scaling = 150;
builder.Writeln("Wide characters");

// Add run of text and add 1pt of extra horizontal spacing between each character.
builder.Font.Spacing = 1;
builder.Writeln("Expanded by 1pt");

// Add run of text and bring characters closer together by 1pt.
builder.Font.Spacing = -1;
builder.Writeln("Condensed by 1pt");

doc.Save(ArtifactsDir + "Font.ScalingSpacing.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
