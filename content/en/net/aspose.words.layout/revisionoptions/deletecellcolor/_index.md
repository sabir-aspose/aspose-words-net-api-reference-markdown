---
title: "DeleteCellColor"
second_title: "Aspose.Words for .NET"
description: "Customize your spreadsheet with the RevisionOptions DeleteCellColor property. Easily set a unique color for deleted cells, enhancing clarity and organization."
type: docs
url: "/net/aspose.words.layout/revisionoptions/deletecellcolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words.layout/revisionoptions/deletecellcolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:31+00:00"
---
## RevisionOptions.DeleteCellColor property {#revisionoptionsdeletecellcolor-property}

Allows to specify the color to be used for deleted cells Deletion. Default value is Pink.

```csharp
public RevisionColor DeleteCellColor { get; set; }
```

## Examples {#examples}

Shows how to work with insert/delete cell revision color.

```csharp
Document doc = new Document(MyDir + "Cell revisions.docx");

doc.LayoutOptions.RevisionOptions.InsertCellColor = RevisionColor.LightBlue;
doc.LayoutOptions.RevisionOptions.DeleteCellColor = RevisionColor.DarkRed;

doc.Save(ArtifactsDir + "Revision.RevisionCellColor.pdf");
```

### See Also {#see-also}

* enum [RevisionColor](../../revisioncolor/)
* class [RevisionOptions](../)
* namespace [Aspose.Words.Layout](../../../aspose.words.layout/)
* assembly [Aspose.Words](../../../)
