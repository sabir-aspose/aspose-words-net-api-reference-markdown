---
title: "Shadow"
second_title: "Aspose.Words for .NET"
description: "Discover the Font Shadow property, enhance your text with stylish shadow effects for a striking visual appeal in your designs."
type: docs
url: "/net/aspose.words/font/shadow/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/shadow/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:22+00:00"
---
## Font.Shadow property {#fontshadow-property}

True if the font is formatted as shadowed.

```csharp
public bool Shadow { get; set; }
```

## Examples {#examples}

Shows how to create a run of text formatted with a shadow.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Set the Shadow flag to apply an offset shadow effect,
// making it look like the letters are floating above the page.
builder.Font.Shadow = true;
builder.Font.Size = 36;

builder.Writeln("This text has a shadow.");

doc.Save(ArtifactsDir + "Font.Shadow.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
