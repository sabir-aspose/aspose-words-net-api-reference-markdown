---
title: "Remove"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove X values, Y values, and bubble sizes from your chart series with the ChartSeries Remove method. Streamline your data visualization today!"
type: docs
url: "/net/aspose.words.drawing.charts/chartseries/remove/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartseries/remove/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:19:11+00:00"
---
## ChartSeries.Remove method {#chartseriesremove-method}

Removes the X value, Y value, and bubble size, if supported, from the chart series at the specified index. The corresponding data point and data label are also removed.

```csharp
public void Remove(int index)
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

* class [ChartSeries](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
