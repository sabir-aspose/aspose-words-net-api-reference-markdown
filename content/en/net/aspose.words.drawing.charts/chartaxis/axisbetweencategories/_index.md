---
title: "AxisBetweenCategories"
second_title: "Aspose.Words for .NET"
description: "Discover the ChartAxis AxisBetweenCategories property\u2014control value axis positioning for enhanced category visualization in your charts. Optimize your data presentation!"
type: docs
url: "/net/aspose.words.drawing.charts/chartaxis/axisbetweencategories/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartaxis/axisbetweencategories/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:16:44+00:00"
---
## ChartAxis.AxisBetweenCategories property {#chartaxisaxisbetweencategories-property}

Gets or sets a flag indicating whether the value axis crosses the category axis between categories.

```csharp
public bool AxisBetweenCategories { get; set; }
```

## Remarks {#remarks}

The property has effect only for value axes. It is not supported by MS Office 2016 new charts.

## Examples {#examples}

Shows how to get a graph axis to cross at a custom location.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Column, 450, 250);
Chart chart = shape.Chart;

Assert.That(chart.Series.Count, Is.EqualTo(3));
Assert.That(chart.Series[0].Name, Is.EqualTo("Series 1"));
Assert.That(chart.Series[1].Name, Is.EqualTo("Series 2"));
Assert.That(chart.Series[2].Name, Is.EqualTo("Series 3"));

// For column charts, the Y-axis crosses at zero by default,
// which means that columns for all values below zero point down to represent negative values.
// We can set a different value for the Y-axis crossing. In this case, we will set it to 3.
ChartAxis axis = chart.AxisX;
axis.Crosses = AxisCrosses.Custom;
axis.CrossesAt = 3;
axis.AxisBetweenCategories = true;

doc.Save(ArtifactsDir + "Charts.AxisCross.docx");
```

### See Also {#see-also}

* class [ChartAxis](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
