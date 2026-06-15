---
title: "Orientation"
second_title: "Aspose.Words for .NET"
description: "Discover the ChartDataLabel Orientation property to easily customize label text orientation for enhanced data visualization and clarity in your charts."
type: docs
url: "/net/aspose.words.drawing.charts/chartdatalabel/orientation/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartdatalabel/orientation/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:17:29+00:00"
---
## ChartDataLabel.Orientation property {#chartdatalabelorientation-property}

Gets or sets the orientation of the label text.

```csharp
public ShapeTextOrientation Orientation { get; set; }
```

## Remarks {#remarks}

The default value is Horizontal.

## Examples {#examples}

Shows how to change orientation and rotation for data labels.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Column, 432, 252);
ChartSeries series = shape.Chart.Series[0];
ChartDataLabelCollection dataLabels = series.DataLabels;

// Show data labels.
series.HasDataLabels = true;
dataLabels.ShowValue = true;
dataLabels.ShowCategoryName = true;

// Define data label shape.
dataLabels.Format.ShapeType = ChartShapeType.UpArrow;
dataLabels.Format.Stroke.Fill.Solid(Color.DarkBlue);

// Set data label orientation and rotation for the entire series.
dataLabels.Orientation = ShapeTextOrientation.VerticalFarEast;
dataLabels.Rotation = -45;

// Change orientation and rotation of the first data label.
dataLabels[0].Orientation = ShapeTextOrientation.Horizontal;
dataLabels[0].Rotation = 45;

doc.Save(ArtifactsDir + "Charts.LabelOrientationRotation.docx");
```

### See Also {#see-also}

* enum [ShapeTextOrientation](../../../aspose.words.drawing/shapetextorientation/)
* class [ChartDataLabel](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
