---
title: "Font"
second_title: "Aspose.Words for .NET"
description: "Customize your ChartAxisTitle with versatile font options. Enhance your data visualization with unique axis title formatting for clearer insights."
type: docs
url: "/net/aspose.words.drawing.charts/chartaxistitle/font/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartaxistitle/font/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:17:10+00:00"
---
## ChartAxisTitle.Font property {#chartaxistitlefont-property}

Provides access to the font formatting of the axis title.

```csharp
public Font Font { get; }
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

* class [Font](../../../aspose.words/font/)
* class [ChartAxisTitle](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
