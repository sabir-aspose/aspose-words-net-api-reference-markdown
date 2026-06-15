---
title: "DoughnutHoleSize"
second_title: "Aspose.Words for .NET"
description: "Discover the ChartSeriesGroup DoughnutHoleSize property to easily customize your doughnut chart's hole size percentage for enhanced data visualization."
type: docs
url: "/net/aspose.words.drawing.charts/chartseriesgroup/doughnutholesize/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartseriesgroup/doughnutholesize/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:19:25+00:00"
---
## ChartSeriesGroup.DoughnutHoleSize property {#chartseriesgroupdoughnutholesize-property}

Gets or sets the hole size of the parent doughnut chart as a percentage.

```csharp
public int DoughnutHoleSize { get; set; }
```

## Remarks {#remarks}

Applies only to series groups of the Doughnut type.

The range of acceptable values is from 0 to 90 inclusive. The default value is 75.

## Examples {#examples}

Shows how to create and format Doughnut chart.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Doughnut, 400, 400);
Chart chart = shape.Chart;
// Delete the default generated series.
chart.Series.Clear();

string[] categories = new string[] { "Category 1", "Category 2", "Category 3" };
chart.Series.Add("Series 1", categories, new double[] { 4, 2, 5 });

// Format the Doughnut chart.
ChartSeriesGroup seriesGroup = chart.SeriesGroups[0];
seriesGroup.DoughnutHoleSize = 10;
seriesGroup.FirstSliceAngle = 270;

doc.Save(ArtifactsDir + "Charts.DoughnutChart.docx");
```

### See Also {#see-also}

* class [ChartSeriesGroup](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
