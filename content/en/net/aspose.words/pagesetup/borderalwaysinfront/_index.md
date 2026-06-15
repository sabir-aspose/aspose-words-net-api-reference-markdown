---
title: "BorderAlwaysInFront"
second_title: "Aspose.Words for .NET"
description: "Discover the PageSetup BorderAlwaysInFront property to optimize page borders, enhancing layout and visibility for intersecting texts and objects."
type: docs
url: "/net/aspose.words/pagesetup/borderalwaysinfront/"
source_url: "https://reference.aspose.com/words/net/aspose.words/pagesetup/borderalwaysinfront/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:18+00:00"
---
## PageSetup.BorderAlwaysInFront property {#pagesetupborderalwaysinfront-property}

Specifies where the page border is positioned relative to intersecting texts and objects.

```csharp
public bool BorderAlwaysInFront { get; set; }
```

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

* class [PageSetup](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
