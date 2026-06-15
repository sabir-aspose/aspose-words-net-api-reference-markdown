---
title: "MirrorIndents"
second_title: "Aspose.Words for .NET"
description: "Discover how the ParagraphFormat MirrorIndents property enhances your document formatting by ensuring consistent left and right indents for a polished look."
type: docs
url: "/net/aspose.words/paragraphformat/mirrorindents/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraphformat/mirrorindents/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:50+00:00"
---
## ParagraphFormat.MirrorIndents property {#paragraphformatmirrorindents-property}

Gets or sets a flag indicating whether the left and right indents are of the same width.

```csharp
public bool MirrorIndents { get; set; }
```

## Examples {#examples}

Show how to make left and right indents the same.

```csharp
Document doc = new Document(MyDir + "Document.docx");
ParagraphFormat format = doc.FirstSection.Body.Paragraphs[0].ParagraphFormat;

format.MirrorIndents = true;

doc.Save(ArtifactsDir + "ParagraphFormat.MirrorIndents.docx");
```

### See Also {#see-also}

* class [ParagraphFormat](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
