---
title: "HyphenationZone"
second_title: "Aspose.Words for .NET"
description: "Optimize text layout with the HyphenationZone property. Control hyphenation distance from the right margin for cleaner, professional documents."
type: docs
url: "/net/aspose.words.settings/hyphenationoptions/hyphenationzone/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/hyphenationoptions/hyphenationzone/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:56:40+00:00"
---
## HyphenationOptions.HyphenationZone property {#hyphenationoptionshyphenationzone-property}

Gets or sets the distance in 1/20 of a point from the right margin within which you do not want to hyphenate words. Default value for this property is 360 (0.25 inch).

```csharp
public int HyphenationZone { get; set; }
```

## Examples {#examples}

Shows how to configure automatic hyphenation.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Size = 24;
builder.Writeln("Lorem ipsum dolor sit amet, consectetur adipiscing elit, " +
                "sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.");

doc.HyphenationOptions.AutoHyphenation = true;
doc.HyphenationOptions.ConsecutiveHyphenLimit = 2;
doc.HyphenationOptions.HyphenationZone = 720;
doc.HyphenationOptions.HyphenateCaps = true;

doc.Save(ArtifactsDir + "Document.HyphenationOptions.docx");
```

### See Also {#see-also}

* class [HyphenationOptions](../)
* namespace [Aspose.Words.Settings](../../../aspose.words.settings/)
* assembly [Aspose.Words](../../../)
