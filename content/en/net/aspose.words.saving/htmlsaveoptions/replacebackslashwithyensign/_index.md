---
title: "ReplaceBackslashWithYenSign"
second_title: "Aspose.Words for .NET"
description: "Discover how the HtmlSaveOptions ReplaceBackslashWithYenSign property enhances your HTML output by converting backslashes to yen signs. Default, false."
type: docs
url: "/net/aspose.words.saving/htmlsaveoptions/replacebackslashwithyensign/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/htmlsaveoptions/replacebackslashwithyensign/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:51:21+00:00"
---
## HtmlSaveOptions.ReplaceBackslashWithYenSign property {#htmlsaveoptionsreplacebackslashwithyensign-property}

Specifies whether backslash characters should be replaced with yen signs. Default value is `false`.

```csharp
public bool ReplaceBackslashWithYenSign { get; set; }
```

## Remarks {#remarks}

By default, Aspose.Words mimics MS Word’s behavior and doesn’t replace backslash characters with yen signs in generated HTML documents. However, previous versions of Aspose.Words performed such replacements in certain scenarios. This flag enables backward compatibility with previous versions of Aspose.Words.

## Examples {#examples}

Shows how to replace backslash characters with yen signs (Html).

```csharp
Document doc = new Document(MyDir + "Korean backslash symbol.docx");

// By default, Aspose.Words mimics MS Word's behavior and doesn't replace backslash characters with yen signs in
// generated HTML documents. However, previous versions of Aspose.Words performed such replacements in certain
// scenarios. This flag enables backward compatibility with previous versions of Aspose.Words.
HtmlSaveOptions saveOptions = new HtmlSaveOptions();
saveOptions.ReplaceBackslashWithYenSign = true;

doc.Save(ArtifactsDir + "HtmlSaveOptions.ReplaceBackslashWithYenSign.html", saveOptions);
```

### See Also {#see-also}

* class [HtmlSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
