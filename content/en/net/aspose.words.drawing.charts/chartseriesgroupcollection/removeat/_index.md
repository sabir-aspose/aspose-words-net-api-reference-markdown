---
title: "RemoveAt"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove a series group with the ChartSeriesGroupCollection RemoveAt method. Simplify your chart management by eliminating unwanted data."
type: docs
url: "/net/aspose.words.drawing.charts/chartseriesgroupcollection/removeat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chartseriesgroupcollection/removeat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:19:35+00:00"
---
## ChartSeriesGroupCollection.RemoveAt method {#chartseriesgroupcollectionremoveat-method}

Removes a series group at the specified index. All child series will be removed from the chart.

```csharp
public void RemoveAt(int index)
```

## Examples {#examples}

Show how to remove secondary axis.

```csharp
Document doc = new Document(MyDir + "Combo chart.docx");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
Chart chart = shape.Chart;
ChartSeriesGroupCollection seriesGroups = chart.SeriesGroups;

// Find secondary axis and remove from the collection.
for (int i = 0; i < seriesGroups.Count; i++)
    if (seriesGroups[i].AxisGroup == AxisGroup.Secondary)
        seriesGroups.RemoveAt(i);
```

### See Also {#see-also}

* class [ChartSeriesGroupCollection](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
