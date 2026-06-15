---
title: "HyphenationOptions"
second_title: "Aspose.Words for .NET"
description: "Explore the Document HyphenationOptions property to customize hyphenation settings, enhancing readability and improving your document's presentation."
type: docs
url: "/net/aspose.words/document/hyphenationoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/hyphenationoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:35+00:00"
---
## Document.HyphenationOptions property {#documenthyphenationoptions-property}

Provides access to document hyphenation options.

```csharp
public HyphenationOptions HyphenationOptions { get; }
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

* class [HyphenationOptions](../../../aspose.words.settings/hyphenationoptions/)
* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
