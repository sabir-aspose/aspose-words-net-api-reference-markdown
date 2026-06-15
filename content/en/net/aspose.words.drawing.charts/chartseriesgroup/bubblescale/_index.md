---
title: "BubbleScale"
second_title: "Aspose.Words for .NET"
description: "Discover the ChartSeriesGroup BubbleScale property to customize bubble sizes in your charts, enhancing data visualization and user engagement."
type: docs
url: "/net/aspose.words.drawing.charts/chartseriesgroup/bubblescale/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartseriesgroup/bubblescale/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:19:24+00:00"
---
## ChartSeriesGroup.BubbleScale property {#chartseriesgroupbubblescale-property}

Gets or sets the size of the bubbles as a percentage of their default size.

```csharp
public int BubbleScale { get; set; }
```

## Remarks {#remarks}

Applies only to series groups of the Bubble and Bubble3D types.

The range of acceptable values is from 0 to 300 inclusive. The default value is 100.

## Examples {#examples}

Show how to set size of the bubbles.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert a bubble 3D chart.
Shape shape = builder.InsertChart(ChartType.Bubble3D, 450, 250);
ChartSeriesGroup seriesGroup = shape.Chart.SeriesGroups[0];

// Set bubble scale to 200%.
seriesGroup.BubbleScale = 200;

doc.Save(ArtifactsDir + "Charts.BubbleScale.docx");
```

### See Also {#see-also}

* class [ChartSeriesGroup](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
