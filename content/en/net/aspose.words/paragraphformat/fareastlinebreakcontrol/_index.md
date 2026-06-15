---
title: "FarEastLineBreakControl"
second_title: "Aspose.Words for .NET"
description: "Discover the ParagraphFormat FarEastLineBreakControl property, enabling East Asian line-breaking rules for precise text formatting in your documents."
type: docs
url: "/net/aspose.words/paragraphformat/fareastlinebreakcontrol/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraphformat/fareastlinebreakcontrol/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:39+00:00"
---
## ParagraphFormat.FarEastLineBreakControl property {#paragraphformatfareastlinebreakcontrol-property}

Gets or sets a flag indicating whether East Asian line-breaking rules are applied to the current paragraph.

```csharp
public bool FarEastLineBreakControl { get; set; }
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
