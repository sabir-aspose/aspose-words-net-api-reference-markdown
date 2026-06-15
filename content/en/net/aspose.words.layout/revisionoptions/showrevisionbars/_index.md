---
title: "ShowRevisionBars"
second_title: "Aspose.Words for .NET"
description: "Discover how the ShowRevisionBars property in RevisionOptions enhances document clarity by displaying revision bars for edited content. Default, true."
type: docs
url: "/net/aspose.words.layout/revisionoptions/showrevisionbars/"
source_url: "https://reference.aspose.com/words/net/aspose.words.layout/revisionoptions/showrevisionbars/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:45+00:00"
---
## RevisionOptions.ShowRevisionBars property {#revisionoptionsshowrevisionbars-property}

Allows to specify whether revision bars should be rendered near lines containing revised content. Default value is `true`.

```csharp
public bool ShowRevisionBars { get; set; }
```

## Examples {#examples}

Shows how to alter the appearance of revisions in a rendered output document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert a revision, then change the color of all revisions to green.
builder.Writeln("This is not a revision.");
doc.StartTrackRevisions("John Doe", DateTime.Now);
builder.Writeln("This is a revision.");
doc.StopTrackRevisions();
builder.Writeln("This is not a revision.");

// Remove the bar that appears to the left of every revised line.
doc.LayoutOptions.RevisionOptions.InsertedTextColor = RevisionColor.BrightGreen;
doc.LayoutOptions.RevisionOptions.ShowRevisionBars = false;
doc.LayoutOptions.RevisionOptions.RevisionBarsPosition = HorizontalAlignment.Right;

doc.Save(ArtifactsDir + "Revision.LayoutOptionsRevisions.pdf");
```

### See Also {#see-also}

* class [RevisionOptions](../)
* namespace [Aspose.Words.Layout](../../../aspose.words.layout/)
* assembly [Aspose.Words](../../../)
