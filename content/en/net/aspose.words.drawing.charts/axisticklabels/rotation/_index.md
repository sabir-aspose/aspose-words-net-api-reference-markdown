---
title: "Rotation"
second_title: "Aspose.Words for .NET"
description: "Adjust AxisTickLabels rotation for optimal readability. Customize tick label angles in degrees to enhance your chart's clarity and visual appeal."
type: docs
url: "/net/aspose.words.drawing.charts/axisticklabels/rotation/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/axisticklabels/rotation/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:16:22+00:00"
---
## AxisTickLabels.Rotation property {#axisticklabelsrotation-property}

Gets or sets the rotation of the tick labels in degrees.

```csharp
public int Rotation { get; set; }
```

## Remarks {#remarks}

The range of acceptable values is from -180 to 180 inclusive. The default value is 0.

## Examples {#examples}

Shows how to change orientation and rotation for axis tick labels.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert a column chart.
Shape shape = builder.InsertChart(ChartType.Column, 432, 252);
AxisTickLabels xTickLabels = shape.Chart.AxisX.TickLabels;
AxisTickLabels yTickLabels = shape.Chart.AxisY.TickLabels;

// Set axis tick label orientation and rotation.
xTickLabels.Orientation = ShapeTextOrientation.VerticalFarEast;
xTickLabels.Rotation = -30;
yTickLabels.Orientation = ShapeTextOrientation.Horizontal;
yTickLabels.Rotation = 45;

doc.Save(ArtifactsDir + "Charts.TickLabelsOrientationRotation.docx");
```

### See Also {#see-also}

* class [AxisTickLabels](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
