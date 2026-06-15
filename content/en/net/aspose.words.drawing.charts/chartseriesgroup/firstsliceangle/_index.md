---
title: "FirstSliceAngle"
second_title: "Aspose.Words for .NET"
description: "Discover the ChartSeriesGroup FirstSliceAngle property to customize your pie chart's first slice angle in degrees for enhanced data visualization."
type: docs
url: "/net/aspose.words.drawing.charts/chartseriesgroup/firstsliceangle/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartseriesgroup/firstsliceangle/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:19:26+00:00"
---
## ChartSeriesGroup.FirstSliceAngle property {#chartseriesgroupfirstsliceangle-property}

Gets or sets the angle, in degrees, of the first slice of the parent pie chart.

```csharp
public int FirstSliceAngle { get; set; }
```

## Remarks {#remarks}

Applies to series groups of the Pie, Pie3D and Doughnut types.

The range of acceptable values is from 0 to 360 inclusive. The default value is 0.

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
