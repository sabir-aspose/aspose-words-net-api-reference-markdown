---
title: "TopMargin"
second_title: "Aspose.Words for .NET"
description: "Adjust the PageSetup TopMargin property to customize the distance from the page's top edge to your text, enhancing layout and readability."
type: docs
url: "/net/aspose.words/pagesetup/topmargin/"
source_url: "https://reference.aspose.com/words/net/aspose.words/pagesetup/topmargin/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:57+00:00"
---
## PageSetup.TopMargin property {#pagesetuptopmargin-property}

Returns or sets the distance (in points) between the top edge of the page and the top boundary of the body text.

```csharp
public double TopMargin { get; set; }
```

## Examples {#examples}

Shows how to adjust paper size, orientation, margins, along with other settings for a section.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.PageSetup.PaperSize = PaperSize.Legal;
builder.PageSetup.Orientation = Orientation.Landscape;
builder.PageSetup.TopMargin = ConvertUtil.InchToPoint(1.0);
builder.PageSetup.BottomMargin = ConvertUtil.InchToPoint(1.0);
builder.PageSetup.LeftMargin = ConvertUtil.InchToPoint(1.5);
builder.PageSetup.RightMargin = ConvertUtil.InchToPoint(1.5);
builder.PageSetup.HeaderDistance = ConvertUtil.InchToPoint(0.2);
builder.PageSetup.FooterDistance = ConvertUtil.InchToPoint(0.2);

builder.Writeln("Hello world!");

doc.Save(ArtifactsDir + "PageSetup.PageMargins.docx");
```

### See Also {#see-also}

* class [PageSetup](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
