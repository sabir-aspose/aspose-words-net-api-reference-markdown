---
title: "LegendEntries"
second_title: "Aspose.Words for .NET"
description: "Explore the ChartLegend LegendEntries property to access a comprehensive collection of legend entries for all series and trendlines in your chart."
type: docs
url: "/net/aspose.words.drawing.charts/chartlegend/legendentries/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartlegend/legendentries/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:18:40+00:00"
---
## ChartLegend.LegendEntries property {#chartlegendlegendentries-property}

Returns a collection of legend entries for all series and trendlines of the parent chart.

```csharp
public ChartLegendEntryCollection LegendEntries { get; }
```

## Examples {#examples}

Shows how to work with a legend entry for chart series.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Column, 432, 252);

Chart chart = shape.Chart;
ChartSeriesCollection series = chart.Series;
series.Clear();

string[] categories = new string[] { "AW Category 1", "AW Category 2" };

ChartSeries series1 = series.Add("Series 1", categories, new double[] { 1, 2 });
series.Add("Series 2", categories, new double[] { 3, 4 });
series.Add("Series 3", categories, new double[] { 5, 6 });
series.Add("Series 4", categories, new double[] { 0, 0 });

ChartLegendEntryCollection legendEntries = chart.Legend.LegendEntries;
legendEntries[3].IsHidden = true;

doc.Save(ArtifactsDir + "Charts.LegendEntries.docx");
```

### See Also {#see-also}

* class [ChartLegendEntryCollection](../../chartlegendentrycollection/)
* class [ChartLegend](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
