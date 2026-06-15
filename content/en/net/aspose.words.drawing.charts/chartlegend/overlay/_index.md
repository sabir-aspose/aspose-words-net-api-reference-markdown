---
title: "Overlay"
second_title: "Aspose.Words for .NET"
description: "Control chart element overlap with the ChartLegend Overlay property. Enhance your data visualization with customizable legend settings for clearer insights."
type: docs
url: "/net/aspose.words.drawing.charts/chartlegend/overlay/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartlegend/overlay/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:18:40+00:00"
---
## ChartLegend.Overlay property {#chartlegendoverlay-property}

Determines whether other chart elements shall be allowed to overlap legend. Default value is `false`.

```csharp
public bool Overlay { get; set; }
```

## Examples {#examples}

Shows how to edit the appearance of a chart’s legend.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Line, 450, 300);
Chart chart = shape.Chart;

Assert.That(chart.Series.Count, Is.EqualTo(3));
Assert.That(chart.Series[0].Name, Is.EqualTo("Series 1"));
Assert.That(chart.Series[1].Name, Is.EqualTo("Series 2"));
Assert.That(chart.Series[2].Name, Is.EqualTo("Series 3"));

// Move the chart's legend to the top right corner.
ChartLegend legend = chart.Legend;
legend.Position = LegendPosition.TopRight;

// Give other chart elements, such as the graph, more room by allowing them to overlap the legend.
legend.Overlay = true;

doc.Save(ArtifactsDir + "Charts.ChartLegend.docx");
```

### See Also {#see-also}

* class [ChartLegend](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
