---
title: "FromString"
second_title: "Aspose.Words for .NET"
description: "Discover the ChartXValue FromString method to effortlessly create String-type ChartXValue instances. Enhance your data visualization today!"
type: docs
url: "/net/aspose.words.drawing.charts/chartxvalue/fromstring/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartxvalue/fromstring/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:19:49+00:00"
---
## ChartXValue.FromString method {#chartxvaluefromstring-method}

Creates a [`ChartXValue`](../) instance of the String type.

```csharp
public static ChartXValue FromString(string value)
```

## Examples {#examples}

Shows how to add/remove chart data values.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder();

Shape shape = builder.InsertChart(ChartType.Column, 432, 252);
Chart chart = shape.Chart;
ChartSeries department1Series = chart.Series[0];
ChartSeries department2Series = chart.Series[1];

// Remove the first value in the both series.
department1Series.Remove(0);
department2Series.Remove(0);

// Add new values to the both series.
ChartXValue newXCategory = ChartXValue.FromString("Q1, 2023");
department1Series.Add(newXCategory, ChartYValue.FromDouble(10.3));
department2Series.Add(newXCategory, ChartYValue.FromDouble(5.7));

doc.Save(ArtifactsDir + "Charts.ChartDataValues.docx");
```

### See Also {#see-also}

* class [ChartXValue](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
