---
title: "ChartLegendEntry"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.ChartLegendEntry class for creating dynamic chart legends. Enhance your data visualization with seamless integration and customization."
type: docs
url: "/net/aspose.words.drawing.charts/chartlegendentry/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartlegendentry/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:18:42+00:00"
---
## ChartLegendEntry class {#chartlegendentry-class}

Represents a chart legend entry.

To learn more, visit the [Working with Charts](https://docs.aspose.com/words/net/working-with-charts/) documentation article.

```csharp
public class ChartLegendEntry
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Font](../../aspose.words.drawing.charts/chartlegendentry/font/) { get; } | Provides access to the font formatting of this legend entry. |
| [IsHidden](../../aspose.words.drawing.charts/chartlegendentry/ishidden/) { get; set; } | Gets or sets a value indicating whether this entry is hidden in the chart legend. The default value is **false**. |

## Remarks {#remarks}

A legend entry corresponds to a specific chart series or trendline.

The text of the entry is the name of the series or trendline. The text cannot be changed.

## Examples {#examples}

Shows how to work with a legend font.

```csharp
Document doc = new Document(MyDir + "Reporting engine template - Chart series.docx");
Chart chart = ((Shape)doc.GetChild(NodeType.Shape, 0, true)).Chart;

ChartLegend chartLegend = chart.Legend;
// Set default font size all legend entries.
chartLegend.Font.Size = 14;
// Change font for specific legend entry.
chartLegend.LegendEntries[1].Font.Italic = true;
chartLegend.LegendEntries[1].Font.Size = 12;
// Get legend entry for chart series.
ChartLegendEntry legendEntry = chart.Series[0].LegendEntry;

doc.Save(ArtifactsDir + "Charts.LegendFont.docx");
```

### See Also {#see-also}

* namespace [Aspose.Words.Drawing.Charts](../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../)
