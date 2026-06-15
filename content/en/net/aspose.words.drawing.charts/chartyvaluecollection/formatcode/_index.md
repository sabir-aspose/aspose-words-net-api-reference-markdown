---
title: "FormatCode"
second_title: "Aspose.Words for .NET"
description: "Discover the ChartYValueCollection FormatCode property to easily customize Y value formatting. Enhance your data visualization with precision!"
type: docs
url: "/net/aspose.words.drawing.charts/chartyvaluecollection/formatcode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartyvaluecollection/formatcode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:08+00:00"
---
## ChartYValueCollection.FormatCode property {#chartyvaluecollectionformatcode-property}

Gets or sets the format code applied to the Y values.

```csharp
public string FormatCode { get; set; }
```

## Remarks {#remarks}

Number formatting is used to change the way values appears in the chart. The examples of number formats:

Number - “#,##0.00”

Currency - “"$"#,##0.00”

Time - “[$-x-systime]h:mm:ss AM/PM”

Date - “d/mm/yyyy”

Percentage - “0.00%”

Fraction - “# ?/?”

Scientific - “0.00E+00”

Accounting - “*-"$"* #,##0.00*-;-"$"* #,##0.00_-;*-"$"* "-"??*-;*-@*-”

Custom with color - “[Red]-#,##0.0”

## Examples {#examples}

Shows how to work with the format code of the chart data.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert a Bubble chart.
Shape shape = builder.InsertChart(ChartType.Bubble, 432, 252);
Chart chart = shape.Chart;

// Delete default generated series.
chart.Series.Clear();

ChartSeries series = chart.Series.Add(
    "Series1",
    new double[] { 1, 1.9, 2.45, 3 },
    new double[] { 1, -0.9, 1.82, 0 },
    new double[] { 2, 1.1, 2.95, 2 });

// Show data labels.
series.HasDataLabels = true;
series.DataLabels.ShowCategoryName = true;
series.DataLabels.ShowValue = true;
series.DataLabels.ShowBubbleSize = true;

// Set data format codes.
series.XValues.FormatCode = "#,##0.0#";
series.YValues.FormatCode = "#,##0.0#;[Red]\\-#,##0.0#";
series.BubbleSizes.FormatCode = "#,##0.0#";

doc.Save(ArtifactsDir + "Charts.FormatCode.docx");
```

### See Also {#see-also}

* class [ChartYValueCollection](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
