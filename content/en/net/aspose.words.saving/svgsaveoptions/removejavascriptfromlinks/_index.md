---
title: "RemoveJavaScriptFromLinks"
second_title: "Aspose.Words for .NET"
description: "Optimize SVG files with SvgSaveOptions, easily remove JavaScript from links for cleaner code. Enhance performance and security with this simple setting!"
type: docs
url: "/net/aspose.words.saving/svgsaveoptions/removejavascriptfromlinks/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/svgsaveoptions/removejavascriptfromlinks/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:42+00:00"
---
## SvgSaveOptions.RemoveJavaScriptFromLinks property {#svgsaveoptionsremovejavascriptfromlinks-property}

Specifies whether JavaScript will be removed from links. Default is `false`. If this option is enabled, all links containing JavaScript will be replaced with “javascript:void(0)”.

```csharp
public bool RemoveJavaScriptFromLinks { get; set; }
```

## Examples {#examples}

Shows how to remove JavaScript from the links (svg).

```csharp
Document doc = new Document(MyDir + "JavaScript in HREF.docx");

SvgSaveOptions saveOptions = new SvgSaveOptions();
saveOptions.RemoveJavaScriptFromLinks = true;

doc.Save(ArtifactsDir + "SvgSaveOptions.RemoveJavaScriptFromLinksSvg.html", saveOptions);
```

### See Also {#see-also}

* class [SvgSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
