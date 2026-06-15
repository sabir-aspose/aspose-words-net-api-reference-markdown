---
title: "IsLinkedToSource"
second_title: "Aspose.Words for .NET"
description: "Discover how the ChartNumberFormat IsLinkedToSource property enhances your data visualization by linking format codes to source cells. Learn more now!"
type: docs
url: "/net/aspose.words.drawing.charts/chartnumberformat/islinkedtosource/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartnumberformat/islinkedtosource/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:18:58+00:00"
---
## ChartNumberFormat.IsLinkedToSource property {#chartnumberformatislinkedtosource-property}

Specifies whether the format code is linked to a source cell. Default is true.

```csharp
public bool IsLinkedToSource { get; set; }
```

## Remarks {#remarks}

The NumberFormat will be reset to general if format code is linked to source.

## Examples {#examples}

Shows how to set formatting for chart values.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Column, 500, 300);
Chart chart = shape.Chart;

// Clear the chart's demo data series to start with a clean chart.
chart.Series.Clear();

// Add a custom series to the chart with categories for the X-axis,
// and large respective numeric values for the Y-axis. 
chart.Series.Add("Aspose Test Series",
    new[] { "Word", "PDF", "Excel", "GoogleDocs", "Note" },
    new double[] { 1900000, 850000, 2100000, 600000, 1500000 });

// Set the number format of the Y-axis tick labels to not group digits with commas. 
chart.AxisY.NumberFormat.FormatCode = "#,##0";

// This flag can override the above value and draw the number format from the source cell.
Assert.That(chart.AxisY.NumberFormat.IsLinkedToSource, Is.False);

doc.Save(ArtifactsDir + "Charts.SetNumberFormatToChartAxis.docx");
```

### See Also {#see-also}

* class [ChartNumberFormat](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
