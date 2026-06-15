---
title: "SeriesType"
second_title: "Aspose.Words for .NET"
description: "Discover the ChartSeries SeriesType property to easily identify your chart series type and enhance your data visualization. Unlock powerful insights today!"
type: docs
url: "/net/aspose.words.drawing.charts/chartseries/seriestype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartseries/seriestype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:19:12+00:00"
---
## ChartSeries.SeriesType property {#chartseriesseriestype-property}

Gets the type of this chart series.

```csharp
public ChartSeriesType SeriesType { get; }
```

## Examples {#examples}

Shows how to remove specific chart serie.

```csharp
Document doc = new Document(MyDir + "Reporting engine template - Chart series.docx");
Chart chart = ((Shape)doc.GetChild(NodeType.Shape, 0, true)).Chart;

// Remove all series of the Column type.
for (int i = chart.Series.Count - 1; i >= 0; i--)
{
    if (chart.Series[i].SeriesType == ChartSeriesType.Column)
        chart.Series.RemoveAt(i);
}

chart.Series.Add(
    "Aspose Series",
    new string[] { "Category 1", "Category 2", "Category 3", "Category 4" },
    new double[] { 5.6, 7.1, 2.9, 8.9 });

doc.Save(ArtifactsDir + "Charts.RemoveSpecificChartSeries.docx");
```

### See Also {#see-also}

* enum [ChartSeriesType](../../chartseriestype/)
* class [ChartSeries](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
