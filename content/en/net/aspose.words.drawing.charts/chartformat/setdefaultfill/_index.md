---
title: "SetDefaultFill"
second_title: "Aspose.Words for .NET"
description: "Discover how to use the ChartFormat SetDefaultFill method to effortlessly restore your chart element's fill to its original default value."
type: docs
url: "/net/aspose.words.drawing.charts/chartformat/setdefaultfill/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartformat/setdefaultfill/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:18:27+00:00"
---
## ChartFormat.SetDefaultFill method {#chartformatsetdefaultfill-method}

Resets the fill of the chart element to have the default value.

```csharp
public void SetDefaultFill()
```

## Examples {#examples}

Shows how to reset the fill to the default value defined in the series.

```csharp
Document doc = new Document(MyDir + "DataPoint format.docx");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
ChartSeries series = shape.Chart.Series[0];
ChartDataPoint dataPoint = series.DataPoints[1];

Assert.That(dataPoint.Format.IsDefined, Is.True);

dataPoint.Format.SetDefaultFill();

doc.Save(ArtifactsDir + "Charts.ResetDataPointFill.docx");
```

### See Also {#see-also}

* class [ChartFormat](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
