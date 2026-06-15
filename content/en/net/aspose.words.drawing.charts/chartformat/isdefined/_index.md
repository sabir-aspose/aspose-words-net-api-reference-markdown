---
title: "IsDefined"
second_title: "Aspose.Words for .NET"
description: "Discover if a format is defined with the ChartFormat IsDefined property. Unlock seamless formatting control for your charts today!"
type: docs
url: "/net/aspose.words.drawing.charts/chartformat/isdefined/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartformat/isdefined/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:18:25+00:00"
---
## ChartFormat.IsDefined property {#chartformatisdefined-property}

Gets a flag indicating whether any format is defined.

```csharp
public bool IsDefined { get; }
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
