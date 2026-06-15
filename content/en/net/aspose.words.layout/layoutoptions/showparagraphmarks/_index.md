---
title: "ShowParagraphMarks"
second_title: "Aspose.Words for .NET"
description: "Discover how the LayoutOptions ShowParagraphMarks property enhances text formatting by toggling paragraph marks visibility. Improve your document clarity today!"
type: docs
url: "/net/aspose.words.layout/layoutoptions/showparagraphmarks/"
source_url: "https://reference.aspose.com/words/net/aspose.words.layout/layoutoptions/showparagraphmarks/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:24+00:00"
---
## LayoutOptions.ShowParagraphMarks property {#layoutoptionsshowparagraphmarks-property}

Gets or sets indication of whether paragraph marks are rendered. Default is `false`.

```csharp
public bool ShowParagraphMarks { get; set; }
```

## Examples {#examples}

Shows how to show paragraph marks in a rendered output document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
// Add some paragraphs, then enable paragraph marks to show the ends of paragraphs
// with a pilcrow (¶) symbol when we render the document.
builder.Writeln("Hello world!");
builder.Writeln("Hello again!");

doc.LayoutOptions.ShowParagraphMarks = showParagraphMarks;

doc.Save(ArtifactsDir + "Document.LayoutOptionsParagraphMarks.pdf");
```

### See Also {#see-also}

* class [LayoutOptions](../)
* namespace [Aspose.Words.Layout](../../../aspose.words.layout/)
* assembly [Aspose.Words](../../../)
