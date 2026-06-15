---
title: "WordWrap"
second_title: "Aspose.Words for .NET"
description: "Discover how the ParagraphFormat WordWrap property affects text wrapping in Word. Learn to control Latin text flow for improved document readability."
type: docs
url: "/net/aspose.words/paragraphformat/wordwrap/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraphformat/wordwrap/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:07+00:00"
---
## ParagraphFormat.WordWrap property {#paragraphformatwordwrap-property}

If this property is `false`, Latin text in the middle of a word can be wrapped for the current paragraph. Otherwise Latin text is wrapped by whole words.

```csharp
public bool WordWrap { get; set; }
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
