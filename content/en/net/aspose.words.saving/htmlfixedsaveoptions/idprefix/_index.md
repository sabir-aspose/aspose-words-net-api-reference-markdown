---
title: "IdPrefix"
second_title: "Aspose.Words for .NET"
description: "Discover the HtmlFixedSaveOptions IdPrefix property to customize element IDs in your documents. Enhance organization with tailored prefixes for better output!"
type: docs
url: "/net/aspose.words.saving/htmlfixedsaveoptions/idprefix/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/htmlfixedsaveoptions/idprefix/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:37+00:00"
---
## HtmlFixedSaveOptions.IdPrefix property {#htmlfixedsaveoptionsidprefix-property}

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

Shows how to add a prefix that is prepended to all generated element IDs.

```csharp
Document doc = new Document(MyDir + "Id prefix.docx");

HtmlFixedSaveOptions saveOptions = new HtmlFixedSaveOptions();
saveOptions.IdPrefix = "pfx1_";

doc.Save(ArtifactsDir + "HtmlFixedSaveOptions.IdPrefix.html", saveOptions);
```

### See Also {#see-also}

* class [HtmlFixedSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
