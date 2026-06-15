---
title: "DataTable"
second_title: "Aspose.Words for .NET"
description: "Access and customize your chart's DataTable properties effortlessly. Enhance data visualization with the Show property for clear insights."
type: docs
url: "/net/aspose.words.drawing.charts/chart/datatable/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chart/datatable/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:16:36+00:00"
---
## Chart.DataTable property {#chartdatatable-property}

Provides access to properties of a data table of this chart. The data table can be shown using the [`Show`](../../chartdatatable/show/) property.

```csharp
public ChartDataTable DataTable { get; }
```

## Examples {#examples}

Shows how to show data table with chart series data.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Column, 432, 252);
Chart chart = shape.Chart;

ChartSeriesCollection series = chart.Series;
series.Clear();
double[] xValues = new double[] { 2020, 2021, 2022, 2023 };
series.Add("Series1", xValues, new double[] { 5, 11, 2, 7 });
series.Add("Series2", xValues, new double[] { 6, 5.5, 7, 7.8 });
series.Add("Series3", xValues, new double[] { 10, 8, 7, 9 });

ChartDataTable dataTable = chart.DataTable;
dataTable.Show = true;

dataTable.HasLegendKeys = false;
dataTable.HasHorizontalBorder = false;
dataTable.HasVerticalBorder = false;
dataTable.HasOutlineBorder = false;

dataTable.Font.Italic = true;
dataTable.Format.Stroke.Weight = 1;
dataTable.Format.Stroke.DashStyle = DashStyle.ShortDot;
dataTable.Format.Stroke.Color = Color.DarkBlue;

doc.Save(ArtifactsDir + "Charts.DataTable.docx");
```

### See Also {#see-also}

* class [ChartDataTable](../../chartdatatable/)
* class [Chart](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
