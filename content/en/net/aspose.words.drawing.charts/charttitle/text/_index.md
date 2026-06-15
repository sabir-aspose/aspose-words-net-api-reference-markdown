---
title: "Text"
second_title: "Aspose.Words for .NET"
description: "Customize your chart title effortlessly! Set or get the ChartTitle Text property for a personalized touch. Auto-generate titles when needed."
type: docs
url: "/net/aspose.words.drawing.charts/charttitle/text/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/charttitle/text/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:19:43+00:00"
---
## ChartTitle.Text property {#charttitletext-property}

Gets or sets the text of the chart title. If `null` or empty value is specified, auto generated title will be shown.

```csharp
public string Text { get; set; }
```

## Remarks {#remarks}

Use [`Show`](../show/) option if you need to hide the Title.

## Examples {#examples}

Shows how to insert a chart and set a title.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert a chart shape with a document builder and get its chart.
Shape chartShape = builder.InsertChart(ChartType.Bar, 400, 300);
Chart chart = chartShape.Chart;

// Use the "Title" property to give our chart a title, which appears at the top center of the chart area.
ChartTitle title = chart.Title;
title.Text = "My Chart";
title.Font.Size = 15;
title.Font.Color = Color.Blue;

// Set the "Show" property to "true" to make the title visible. 
title.Show = true;

// Set the "Overlay" property to "true" Give other chart elements more room by allowing them to overlap the title
title.Overlay = true;

doc.Save(ArtifactsDir + "Charts.ChartTitle.docx");
```

### See Also {#see-also}

* class [ChartTitle](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
