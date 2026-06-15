---
title: "DistanceFromText"
second_title: "Aspose.Words for .NET"
description: "Discover the Border DistanceFromText property to easily adjust border spacing from text or page edges in points for enhanced layout control."
type: docs
url: "/net/aspose.words/border/distancefromtext/"
source_url: "https://reference.aspose.com/words/net/aspose.words/border/distancefromtext/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:01:41+00:00"
---
## Border.DistanceFromText property {#borderdistancefromtext-property}

Gets or sets distance of the border from text or from the page edge in points.

```csharp
public double DistanceFromText { get; set; }
```

## Remarks {#remarks}

Has no effect and will be automatically reset to zero for borders of table cells.

## Examples {#examples}

Shows how to create a wide blue band border at the top of the first page.

```csharp
Document doc = new Document();

PageSetup pageSetup = doc.Sections[0].PageSetup;
pageSetup.BorderAlwaysInFront = false;
pageSetup.BorderDistanceFrom = PageBorderDistanceFrom.PageEdge;
pageSetup.BorderAppliesTo = PageBorderAppliesTo.FirstPage;

Border border = pageSetup.Borders[BorderType.Top];
border.LineStyle = LineStyle.Single;
border.LineWidth = 30;
border.Color = Color.Blue;
border.DistanceFromText = 0;

doc.Save(ArtifactsDir + "PageSetup.PageBorderProperties.docx");
```

### See Also {#see-also}

* class [Border](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
