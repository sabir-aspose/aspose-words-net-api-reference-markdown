---
title: "OptimizeOutput"
second_title: "Aspose.Words for .NET"
description: "Optimize your HTML output with the HtmlFixedSaveOptions property. Enhance performance by removing redundant canvases and merging similar glyphs. Default, true."
type: docs
url: "/net/aspose.words.saving/htmlfixedsaveoptions/optimizeoutput/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/htmlfixedsaveoptions/optimizeoutput/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:38+00:00"
---
## HtmlFixedSaveOptions.OptimizeOutput property {#htmlfixedsaveoptionsoptimizeoutput-property}

Flag indicates whether it is required to optimize output. If this flag is set redundant nested canvases and empty canvases are removed, also neighbor glyphs with the same formating are concatenated. Note: The accuracy of the content display may be affected if this property is set to `true`. Default is `true`.

```csharp
public override bool OptimizeOutput { get; set; }
```

## Examples {#examples}

Shows how to simplify a document when saving it to HTML by removing various redundant objects.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

HtmlFixedSaveOptions saveOptions = new HtmlFixedSaveOptions { OptimizeOutput = optimizeOutput };

doc.Save(ArtifactsDir + "HtmlFixedSaveOptions.OptimizeGraphicsOutput.html", saveOptions);

// The size of the optimized version of the document is almost a third of the size of the unoptimized document.
Assert.That(new FileInfo(ArtifactsDir + "HtmlFixedSaveOptions.OptimizeGraphicsOutput.html").Length, Is.EqualTo(optimizeOutput ? 60385 : 191000).Within(200));
```

### See Also {#see-also}

* class [HtmlFixedSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
