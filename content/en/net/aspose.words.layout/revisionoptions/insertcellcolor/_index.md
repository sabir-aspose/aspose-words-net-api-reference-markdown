---
title: "InsertCellColor"
second_title: "Aspose.Words for .NET"
description: "Customize your spreadsheet with the InsertCellColor property in RevisionOptions. Choose your preferred color for inserted cells\u2014default is blue!"
type: docs
url: "/net/aspose.words.layout/revisionoptions/insertcellcolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words.layout/revisionoptions/insertcellcolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:33+00:00"
---
## RevisionOptions.InsertCellColor property {#revisionoptionsinsertcellcolor-property}

Allows to specify the color to be used for inserted cells Insertion. Default value is Blue.

```csharp
public RevisionColor InsertCellColor { get; set; }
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
