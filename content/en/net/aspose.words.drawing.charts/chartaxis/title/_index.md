---
title: "Title"
second_title: "Aspose.Words for .NET"
description: "Discover the ChartAxis Title property for easy access and customization of axis titles, enhancing your data visualization and presentation."
type: docs
url: "/net/aspose.words.drawing.charts/chartaxis/title/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartaxis/title/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:17:04+00:00"
---
## ChartAxis.Title property {#chartaxistitle-property}

Provides access to the axis title properties.

```csharp
public ChartAxisTitle Title { get; }
```

## Examples {#examples}

Shows how to set chart axis title.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Column, 432, 252);

Chart chart = shape.Chart;
ChartSeriesCollection seriesColl = chart.Series;
// Delete default generated series.
seriesColl.Clear();

seriesColl.Add("AW Series 1", new string[] { "AW Category 1", "AW Category 2" }, new double[] { 1, 2 });

ChartAxisTitle chartAxisXTitle = chart.AxisX.Title;
chartAxisXTitle.Text = "Categories";
chartAxisXTitle.Show = true;
ChartAxisTitle chartAxisYTitle = chart.AxisY.Title;
chartAxisYTitle.Text = "Values";
chartAxisYTitle.Show = true;
chartAxisYTitle.Overlay = true;
chartAxisYTitle.Font.Size = 12;
chartAxisYTitle.Font.Color = Color.Blue;

doc.Save(ArtifactsDir + "Charts.ChartAxisTitle.docx");
```

### See Also {#see-also}

* class [ChartAxisTitle](../../chartaxistitle/)
* class [ChartAxis](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
