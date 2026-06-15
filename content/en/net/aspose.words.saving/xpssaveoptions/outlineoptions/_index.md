---
title: "OutlineOptions"
second_title: "Aspose.Words for .NET"
description: "Discover the XpsSaveOptions OutlineOptions property to customize your document's outline settings for enhanced organization and presentation."
type: docs
url: "/net/aspose.words.saving/xpssaveoptions/outlineoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/xpssaveoptions/outlineoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:55:25+00:00"
---
## XpsSaveOptions.OutlineOptions property {#xpssaveoptionsoutlineoptions-property}

Allows to specify outline options.

```csharp
public OutlineOptions OutlineOptions { get; }
```

## Remarks {#remarks}

Note that [`ExpandedOutlineLevels`](../../outlineoptions/expandedoutlinelevels/) option will not work when saving to XPS.

## Examples {#examples}

Shows how to limit the headings’ level that will appear in the outline of a saved XPS document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert headings that can serve as TOC entries of levels 1, 2, and then 3.
builder.ParagraphFormat.StyleIdentifier = StyleIdentifier.Heading1;

Assert.That(builder.ParagraphFormat.IsHeading, Is.True);

builder.Writeln("Heading 1");

builder.ParagraphFormat.StyleIdentifier = StyleIdentifier.Heading2;

builder.Writeln("Heading 1.1");
builder.Writeln("Heading 1.2");

builder.ParagraphFormat.StyleIdentifier = StyleIdentifier.Heading3;

builder.Writeln("Heading 1.2.1");
builder.Writeln("Heading 1.2.2");

// Create an "XpsSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .XPS.
XpsSaveOptions saveOptions = new XpsSaveOptions();

Assert.That(saveOptions.SaveFormat, Is.EqualTo(SaveFormat.Xps));

// The output XPS document will contain an outline, a table of contents that lists headings in the document body.
// Clicking on an entry in this outline will take us to the location of its respective heading.
// Set the "HeadingsOutlineLevels" property to "2" to exclude all headings whose levels are above 2 from the outline.
// The last two headings we have inserted above will not appear.
saveOptions.OutlineOptions.HeadingsOutlineLevels = 2;

doc.Save(ArtifactsDir + "XpsSaveOptions.OutlineLevels.xps", saveOptions);
```

### See Also {#see-also}

* class [OutlineOptions](../../outlineoptions/)
* class [XpsSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
