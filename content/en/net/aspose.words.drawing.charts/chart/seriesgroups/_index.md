---
title: "SeriesGroups"
second_title: "Aspose.Words for .NET"
description: "Explore the Chart SeriesGroups property for easy access to a rich collection of series groups, enhancing your data visualization experience."
type: docs
url: "/net/aspose.words.drawing.charts/chart/seriesgroups/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chart/seriesgroups/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:16:40+00:00"
---
## Chart.SeriesGroups property {#chartseriesgroups-property}

Provides access to a series group collection of this chart.

```csharp
public ChartSeriesGroupCollection SeriesGroups { get; }
```

## Examples {#examples}

Show how to configure gap width and overlap.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertChart(ChartType.Column, 450, 250);
ChartSeriesGroup seriesGroup = shape.Chart.SeriesGroups[0];

// Set column gap width and overlap.
seriesGroup.GapWidth = 450;
seriesGroup.Overlap = -75;

doc.Save(ArtifactsDir + "Charts.ConfigureGapOverlap.docx");
```

### See Also {#see-also}

* class [ChartSeriesGroupCollection](../../chartseriesgroupcollection/)
* class [Chart](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
