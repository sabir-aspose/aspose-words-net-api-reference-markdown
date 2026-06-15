---
title: "ChartAxisCollection"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.ChartAxisCollection class, your go-to solution for managing chart axes efficiently and enhancing your document's data visualization."
type: docs
url: "/net/aspose.words.drawing.charts/chartaxiscollection/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartaxiscollection/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:17:07+00:00"
---
## ChartAxisCollection class {#chartaxiscollection-class}

Represents a collection of chart axes.

```csharp
public class ChartAxisCollection : IEnumerable<ChartAxis>
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Count](../../aspose.words.drawing.charts/chartaxiscollection/count/) { get; } | Gets the number of axes in this collection. |
| [Item](../../aspose.words.drawing.charts/chartaxiscollection/item/) { get; } | Gets the axis at the specified index. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [GetEnumerator](../../aspose.words.drawing.charts/chartaxiscollection/getenumerator/)() | Returns an enumerator object. |

## Examples {#examples}

Shows how to work with axes collection.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Column, 500, 300);
Chart chart = shape.Chart;

// Hide the major grid lines on the primary and secondary Y axes.
foreach (ChartAxis axis in chart.Axes)
{
    if (axis.Type == ChartAxisType.Value)
        axis.HasMajorGridlines = false;
}

doc.Save(ArtifactsDir + "Charts.AxisCollection.docx");
```

### See Also {#see-also}

* class [ChartAxis](../chartaxis/)
* namespace [Aspose.Words.Drawing.Charts](../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../)
