---
title: "HyphenateCaps"
second_title: "Aspose.Words for .NET"
description: "Discover the HyphenateCaps property in HyphenationOptions. Control hyphenation for all-caps words easily\u2014default is set to true. Optimize your text today!"
type: docs
url: "/net/aspose.words.settings/hyphenationoptions/hyphenatecaps/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/hyphenationoptions/hyphenatecaps/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:56:38+00:00"
---
## HyphenationOptions.HyphenateCaps property {#hyphenationoptionshyphenatecaps-property}

Gets or sets value determining whether words written in all capital letters are hyphenated. Default value for this property is `true`.

```csharp
public bool HyphenateCaps { get; set; }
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
