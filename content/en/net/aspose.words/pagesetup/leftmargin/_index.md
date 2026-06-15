---
title: "LeftMargin"
second_title: "Aspose.Words for .NET"
description: "Discover the PageSetup LeftMargin property to easily adjust the left margin in points, enhancing your document's layout and readability."
type: docs
url: "/net/aspose.words/pagesetup/leftmargin/"
source_url: "https://reference.aspose.com/words/net/aspose.words/pagesetup/leftmargin/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:35+00:00"
---
## PageSetup.LeftMargin property {#pagesetupleftmargin-property}

Returns or sets the distance (in points) between the left edge of the page and the left boundary of the body text.

```csharp
public double LeftMargin { get; set; }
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
