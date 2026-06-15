---
title: "Bold"
second_title: "Aspose.Words for .NET"
description: "Discover the Font Bold property, easily identify if your text is bolded, enhancing readability and style for your web design projects."
type: docs
url: "/net/aspose.words/font/bold/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/bold/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:07:55+00:00"
---
## Font.Bold property {#fontbold-property}

True if the font is formatted as bold.

```csharp
public bool Bold { get; set; }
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

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
