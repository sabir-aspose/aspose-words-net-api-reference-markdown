---
title: "Rotation"
second_title: "Aspose.Words for .NET"
description: "ChartTitle Rotation property. Gets or sets the rotation of the chart title in degrees."
type: docs
url: "/net/aspose.words.drawing.charts/charttitle/rotation/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/charttitle/rotation/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:19:41+00:00"
---
## ChartTitle.Rotation property {#charttitlerotation-property}

Gets or sets the rotation of the chart title in degrees.

```csharp
public int Rotation { get; set; }
```

## Remarks {#remarks}

The range of acceptable values is from -180 to 180 inclusive. The default value is 0.

## Examples {#examples}

Shows how to set orientation and rotation of chart and axis titles.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
Shape chartShape = builder.InsertChart(ChartType.Column, 400, 300);
Chart chart = chartShape.Chart;

chart.Title.Text = "Sample Chart";
chart.Title.Orientation = ShapeTextOrientation.Horizontal;
chart.Title.Rotation = 90;

// Before setting title properties, make sure that this title will be displayed.
chart.AxisX.Title.Show = true;
chart.AxisX.Title.Text = "X Axis";
chart.AxisX.Title.Orientation = ShapeTextOrientation.Horizontal;
chart.AxisX.Title.Rotation = -90;

doc.Save(ArtifactsDir + "Charts.TitleOrientation.docx");
```

### See Also {#see-also}

* class [ChartTitle](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
