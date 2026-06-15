---
title: "Emboss"
second_title: "Aspose.Words for .NET"
description: "Discover the Font Emboss property, which enhances your text with a stylish embossed effect for eye-catching designs. Elevate your typography today!"
type: docs
url: "/net/aspose.words/font/emboss/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/emboss/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:01+00:00"
---
## Font.Emboss property {#fontemboss-property}

True if the font is formatted as embossed.

```csharp
public bool Emboss { get; set; }
```

## Examples {#examples}

Shows how to apply engraving/embossing effects to text.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Size = 36;
builder.Font.Color = Color.LightBlue;

// Below are two ways of using shadows to apply a 3D-like effect to the text.
// 1 -  Engrave text to make it look like the letters are sunken into the page:
builder.Font.Engrave = true;

builder.Writeln("This text is engraved.");

// 2 -  Emboss text to make it look like the letters pop out of the page:
builder.Font.Engrave = false;
builder.Font.Emboss = true;

builder.Writeln("This text is embossed.");

doc.Save(ArtifactsDir + "Font.EngraveEmboss.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
