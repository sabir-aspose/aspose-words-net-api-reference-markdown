---
title: "PageBorderDistanceFrom"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.PageBorderDistanceFrom enum for precise page border placement. Enhance document formatting with optimal margin positioning."
type: docs
url: "/net/aspose.words/pageborderdistancefrom/"
source_url: "https://reference.aspose.com/words/net/aspose.words/pageborderdistancefrom/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:13+00:00"
---
## PageBorderDistanceFrom enumeration {#pageborderdistancefrom-enumeration}

Specifies the positioning of the page border relative to the page margin.

```csharp
public enum PageBorderDistanceFrom
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Text | `0` | Border position is measured from the page margin. |
| PageEdge | `1` | Border position is measured from the page edge. |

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

* class [PageSetup](../pagesetup/)
* property [BorderDistanceFrom](../pagesetup/borderdistancefrom/)
* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
