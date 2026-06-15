---
title: "ShowHiddenText"
second_title: "Aspose.Words for .NET"
description: "Discover the LayoutOptions ShowHiddenText property, easily control the rendering of hidden text in your documents. Optimize your content visibility today!"
type: docs
url: "/net/aspose.words.layout/layoutoptions/showhiddentext/"
source_url: "https://reference.aspose.com/words/net/aspose.words.layout/layoutoptions/showhiddentext/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:23+00:00"
---
## LayoutOptions.ShowHiddenText property {#layoutoptionsshowhiddentext-property}

Gets or sets indication of whether hidden text in the document is rendered. Default is `false`.

```csharp
public bool ShowHiddenText { get; set; }
```

## Remarks {#remarks}

This property affects all hidden content, not just text.

## Examples {#examples}

Shows how to hide text in a rendered output document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
// Insert hidden text, then specify whether we wish to omit it from a rendered document.
builder.Writeln("This text is not hidden.");
builder.Font.Hidden = true;
builder.Writeln("This text is hidden.");

doc.LayoutOptions.ShowHiddenText = showHiddenText;

doc.Save(ArtifactsDir + "Document.LayoutOptionsHiddenText.pdf");
```

### See Also {#see-also}

* class [LayoutOptions](../)
* namespace [Aspose.Words.Layout](../../../aspose.words.layout/)
* assembly [Aspose.Words](../../../)
