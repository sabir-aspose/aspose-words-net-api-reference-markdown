---
title: "Axes"
second_title: "Aspose.Words for .NET"
description: "Discover the Chart Axes property to access all chart axes effortlessly. Enhance your data visualization with comprehensive axis management."
type: docs
url: "/net/aspose.words.drawing.charts/chart/axes/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chart/axes/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:16:33+00:00"
---
## Chart.Axes property {#chartaxes-property}

Gets a collection of all axes of this chart.

```csharp
public ChartAxisCollection Axes { get; }
```

## Examples {#examples}

Shows how to work with axes collection.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Column, 500, 300);
Chart chart = shape.Chart;

// Hide the major grid lines on the primary and secondary Y axes.
foreach (ChartAxis axis in chart.Axes)
{
    if (axis.Type == ChartAxisType.Value)
        axis.HasMajorGridlines = false;
}

doc.Save(ArtifactsDir + "Charts.AxisCollection.docx");
```

### See Also {#see-also}

* class [ChartAxisCollection](../../chartaxiscollection/)
* class [Chart](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
