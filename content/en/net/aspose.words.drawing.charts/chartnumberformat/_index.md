---
title: "ChartNumberFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.Drawing.Charts.ChartNumberFormat class for advanced number formatting in charts. Enhance your document's visual appeal!"
type: docs
url: "/net/aspose.words.drawing.charts/chartnumberformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartnumberformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:18:55+00:00"
---
## ChartNumberFormat class {#chartnumberformat-class}

Represents number formatting of the parent element.

To learn more, visit the [Working with Charts](https://docs.aspose.com/words/net/working-with-charts/) documentation article.

```csharp
public class ChartNumberFormat
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [FormatCode](../../aspose.words.drawing.charts/chartnumberformat/formatcode/) { get; set; } | Gets or sets the format code applied to a data label. |
| [IsLinkedToSource](../../aspose.words.drawing.charts/chartnumberformat/islinkedtosource/) { get; set; } | Specifies whether the format code is linked to a source cell. Default is true. |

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

* namespace [Aspose.Words.Drawing.Charts](../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../)
