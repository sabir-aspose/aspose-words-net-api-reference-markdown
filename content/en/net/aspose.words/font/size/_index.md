---
title: "Size"
second_title: "Aspose.Words for .NET"
description: "Adjust font size effortlessly with the Font Size property. Customize your text in points for enhanced readability and design appeal."
type: docs
url: "/net/aspose.words/font/size/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/size/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:23+00:00"
---
## Font.Size property {#fontsize-property}

Gets or sets the font size in points.

```csharp
public double Size { get; set; }
```

## Examples {#examples}

Shows how to insert formatted text using DocumentBuilder.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Specify font formatting, then add text.
Aspose.Words.Font font = builder.Font;
font.Size = 16;
font.Bold = true;
font.Color = Color.Blue;
font.Name = "Courier New";
font.Underline = Underline.Dash;

builder.Write("Hello world!");
```

Shows how to format a run of text using its font property.

```csharp
Document doc = new Document();
Run run = new Run(doc, "Hello world!");

Aspose.Words.Font font = run.Font;
font.Name = "Courier New";
font.Size = 36;
font.HighlightColor = Color.Yellow;

doc.FirstSection.Body.FirstParagraph.AppendChild(run);
doc.Save(ArtifactsDir + "Font.CreateFormattedRun.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
