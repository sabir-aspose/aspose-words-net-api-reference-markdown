---
title: "IdPrefix"
second_title: "Aspose.Words for .NET"
description: "Discover the SvgSaveOptions IdPrefix property, which customizes element IDs in your output document for better organization and clarity. Enhance your SVG files today!"
type: docs
url: "/net/aspose.words.saving/svgsaveoptions/idprefix/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/svgsaveoptions/idprefix/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:40+00:00"
---
## SvgSaveOptions.IdPrefix property {#svgsaveoptionsidprefix-property}

Specifies a prefix that is prepended to all generated element IDs in the output document. Default value is null and no prefix is prepended.

```csharp
public string IdPrefix { get; set; }
```

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | The value does not meet the requirements specified above. |

## Remarks {#remarks}

If the prefix is specified, it can contain only letters, digits, underscores, and hyphens, and must start with a letter.

## Examples {#examples}

Shows how to add a prefix that is prepended to all generated element IDs (svg).

```csharp
Document doc = new Document(MyDir + "Id prefix.docx");

SvgSaveOptions saveOptions = new SvgSaveOptions();
saveOptions.IdPrefix = "pfx1_";

doc.Save(ArtifactsDir + "SvgSaveOptions.IdPrefixSvg.html", saveOptions);
```

### See Also {#see-also}

* class [SvgSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
