---
title: "RemoveJavaScriptFromLinks"
second_title: "Aspose.Words for .NET"
description: "Optimize your HTML with the HtmlFixedSaveOptions RemoveJavaScriptFromLinks feature. Enhance security by removing JavaScript from links effortlessly."
type: docs
url: "/net/aspose.words.saving/htmlfixedsaveoptions/removejavascriptfromlinks/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/htmlfixedsaveoptions/removejavascriptfromlinks/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:40+00:00"
---
## HtmlFixedSaveOptions.RemoveJavaScriptFromLinks property {#htmlfixedsaveoptionsremovejavascriptfromlinks-property}

Specifies whether JavaScript will be removed from links. Default is `false`.

```csharp
public bool RemoveJavaScriptFromLinks { get; set; }
```

## Remarks {#remarks}

If this option is enabled, all links containing JavaScript (e.g., links with “javascript:” in the href attribute) will be replaced with “javascript:void(0)”. This can help prevent potential security risks, such as XSS attacks.

## Examples {#examples}

Shows how to remove JavaScript from the links for html fixed documents.

```csharp
Document doc = new Document(MyDir + "JavaScript in HREF.docx");

HtmlFixedSaveOptions saveOptions = new HtmlFixedSaveOptions();
saveOptions.RemoveJavaScriptFromLinks = true;

doc.Save(ArtifactsDir + "HtmlFixedSaveOptions.RemoveJavaScriptFromLinks.html", saveOptions);
```

Shows how to remove JavaScript from the links.

```csharp
Document doc = new Document(MyDir + "JavaScript in HREF.docx");

HtmlSaveOptions saveOptions = new HtmlSaveOptions();
saveOptions.RemoveJavaScriptFromLinks = true;

doc.Save(ArtifactsDir + "HtmlSaveOptions.RemoveJavaScriptFromLinks.html", saveOptions);
```

### See Also {#see-also}

* class [HtmlFixedSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
