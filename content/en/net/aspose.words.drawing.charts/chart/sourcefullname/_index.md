---
title: "SourceFullName"
second_title: "Aspose.Words for .NET"
description: "Discover the Chart SourceFullName property to easily access the path and name of linked XLS/XLSX files for enhanced data visualization."
type: docs
url: "/net/aspose.words.drawing.charts/chart/sourcefullname/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing.charts/chart/sourcefullname/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:16:41+00:00"
---
## Chart.SourceFullName property {#chartsourcefullname-property}

Gets the path and name of an xls/xlsx file this chart is linked to.

```csharp
public string SourceFullName { get; set; }
```

## Examples {#examples}

Shows how to get/set the full name of the external xls/xlsx document if the chart is linked.

```csharp
Document doc = new Document(MyDir + "Shape with linked chart.docx");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);

var sourceFullName = shape.Chart.SourceFullName;
Assert.That(sourceFullName.Contains("Examples\\Data\\Spreadsheet.xlsx"), Is.True);
```

### See Also {#see-also}

* class [Chart](../)
* namespace [Aspose.Words.Drawing.Charts](../../../aspose.words.drawing.charts/)
* assembly [Aspose.Words](../../../)
