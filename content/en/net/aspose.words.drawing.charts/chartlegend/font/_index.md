---
title: "Font"
second_title: "Aspose.Words for .NET"
description: "Customize your ChartLegend font settings effortlessly! Access default formatting and easily override specific legend entries for a polished look."
type: docs
url: "/net/aspose.words.drawing.charts/chartlegend/font/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartlegend/font/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:18:38+00:00"
---
## ChartLegend.Font property {#chartlegendfont-property}

Provides access to the default font formatting of legend entries. To override the font formatting for a specific legend entry, use the[`Font`](../../chartlegendentry/font/) property.

```csharp
public Font Font { get; }
```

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

* class [Font](../../../aspose.words/font/)
* class [ChartLegend](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
