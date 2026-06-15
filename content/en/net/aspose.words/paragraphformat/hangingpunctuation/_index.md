---
title: "HangingPunctuation"
second_title: "Aspose.Words for .NET"
description: "Discover how to enhance your text layout with the Hanging Punctuation property in ParagraphFormat. Optimize readability and style effortlessly!"
type: docs
url: "/net/aspose.words/paragraphformat/hangingpunctuation/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraphformat/hangingpunctuation/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:40+00:00"
---
## ParagraphFormat.HangingPunctuation property {#paragraphformathangingpunctuation-property}

Gets or sets a flag indicating whether hanging punctuation is enabled for the current paragraph.

```csharp
public bool HangingPunctuation { get; set; }
```

## Examples {#examples}

Shows how to set special properties for Asian typography.

```csharp
Document doc = new Document(MyDir + "Document.docx");

ParagraphFormat format = doc.FirstSection.Body.FirstParagraph.ParagraphFormat;
format.FarEastLineBreakControl = true;
format.WordWrap = false;
format.HangingPunctuation = true;

doc.Save(ArtifactsDir + "ParagraphFormat.AsianTypographyProperties.docx");
```

### See Also {#see-also}

* class [ParagraphFormat](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
