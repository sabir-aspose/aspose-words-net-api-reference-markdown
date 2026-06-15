---
title: "HtmlInsertOptions"
second_title: "Aspose.Words for .NET"
description: "Explore Aspose.Words.HtmlInsertOptions enum to customize HTML insertion with the InsertHtml method, enhancing document processing efficiency."
type: docs
url: "/net/aspose.words/htmlinsertoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words/htmlinsertoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:09:12+00:00"
---
## HtmlInsertOptions enumeration {#htmlinsertoptions-enumeration}

Specifies options for the [`InsertHtml`](../documentbuilder/inserthtml/) method.

```csharp
[Flags]
public enum HtmlInsertOptions
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | Use the default options when inserting HTML. |
| UseBuilderFormatting | `1` | Use font and paragraph formatting specified in [`DocumentBuilder`](../documentbuilder/) as base formatting for text inserted from HTML. |
| RemoveLastEmptyParagraph | `2` | Remove the empty paragraph that is normally inserted after HTML that ends with a block-level element. |
| PreserveBlocks | `4` | Preserve properties of block-level elements. |

## Examples {#examples}

Shows how to allows better preserve borders and margins seen.

```csharp
const string html = @"
    <html>
        <div style='border:dotted'>
        <div style='border:solid'>
            <p>paragraph 1</p>
            <p>paragraph 2</p>
        </div>
        </div>
    </html>";

// Set the new mode of import HTML block-level elements.
HtmlInsertOptions insertOptions = HtmlInsertOptions.PreserveBlocks;

DocumentBuilder builder = new DocumentBuilder();
builder.InsertHtml(html, insertOptions);
builder.Document.Save(ArtifactsDir + "DocumentBuilder.PreserveBlocks.docx");
```

### See Also {#see-also}

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
