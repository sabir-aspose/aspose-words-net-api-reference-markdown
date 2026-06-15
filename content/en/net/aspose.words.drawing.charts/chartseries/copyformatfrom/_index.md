---
title: "CopyFormatFrom"
second_title: "Aspose.Words for .NET"
description: "Discover the ChartSeries CopyFormatFrom method to effortlessly replicate data point formats by index, enhancing your charting efficiency and consistency."
type: docs
url: "/net/aspose.words.drawing.charts/chartseries/copyformatfrom/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartseries/copyformatfrom/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:19:03+00:00"
---
## ChartSeries.CopyFormatFrom method {#chartseriescopyformatfrom-method}

Copies default data point format from the data point with the specified index.

```csharp
public void CopyFormatFrom(int dataPointIndex)
```

## Examples {#examples}

Shows how to copy data point format.

```csharp
Document doc = new Document(MyDir + "DataPoint format.docx");

// Get the chart and series to update format.
Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
ChartSeries series = shape.Chart.Series[0];
ChartDataPointCollection dataPoints = series.DataPoints;

Assert.That(dataPoints.HasDefaultFormat(0), Is.True);
Assert.That(dataPoints.HasDefaultFormat(1), Is.False);

// Copy format of the data point with index 1 to the data point with index 2
// so that the data point 2 looks the same as the data point 1.
dataPoints.CopyFormat(0, 1);

Assert.That(dataPoints.HasDefaultFormat(0), Is.True);
Assert.That(dataPoints.HasDefaultFormat(1), Is.True);

// Copy format of the data point with index 0 to the series defaults so that all data points
// in the series that have the default format look the same as the data point 0.
series.CopyFormatFrom(1);

Assert.That(dataPoints.HasDefaultFormat(0), Is.True);
Assert.That(dataPoints.HasDefaultFormat(1), Is.True);

doc.Save(ArtifactsDir + "Charts.CopyDataPointFormat.docx");
```

### See Also {#see-also}

* class [ChartSeries](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
