---
title: "ShowBubbleSize"
second_title: "Aspose.Words for .NET"
description: "Discover how the ShowBubbleSize property in ChartDataLabelCollection enhances your Bubble charts by controlling data label visibility. Boost your data presentation!"
type: docs
url: "/net/aspose.words.drawing.charts/chartdatalabelcollection/showbubblesize/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartdatalabelcollection/showbubblesize/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:17:50+00:00"
---
## ChartDataLabelCollection.ShowBubbleSize property {#chartdatalabelcollectionshowbubblesize-property}

Allows to specify whether bubble size is to be displayed for the data labels of the entire series. Applies only to Bubble charts. Default value is `false`.

```csharp
public bool ShowBubbleSize { get; set; }
```

## Remarks {#remarks}

Value defined for this property can be overridden for an individual data label with using the [`ShowBubbleSize`](../../chartdatalabel/showbubblesize/) property.

## Examples {#examples}

Shows how to work with data labels of a bubble chart.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Chart chart = builder.InsertChart(ChartType.Bubble, 500, 300).Chart;

// Clear the chart's demo data series to start with a clean chart.
chart.Series.Clear();

// Add a custom series with X/Y coordinates and diameter of each of the bubbles. 
ChartSeries series = chart.Series.Add("Aspose Test Series",
    new[] { 2.9, 3.5, 1.1, 4.0, 4.0 },
    new[] { 1.9, 8.5, 2.1, 6.0, 1.5 },
    new[] { 9.0, 4.5, 2.5, 8.0, 5.0 });

// Enable data labels, and then modify their appearance.
series.HasDataLabels = true;
ChartDataLabelCollection dataLabels = series.DataLabels;
dataLabels.ShowBubbleSize = true;
dataLabels.ShowCategoryName = true;
dataLabels.ShowSeriesName = true;
dataLabels.Separator = " & ";

doc.Save(ArtifactsDir + "Charts.DataLabelsBubbleChart.docx");
```

### See Also {#see-also}

* class [ChartDataLabelCollection](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
