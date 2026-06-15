---
title: "BlockImportMode"
second_title: "Aspose.Words for .NET"
description: "Discover HtmlLoadOptions' BlockImportMode property to customize block-level element imports. Control merging for optimal content management!"
type: docs
url: "/net/aspose.words.loading/htmlloadoptions/blockimportmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/htmlloadoptions/blockimportmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:45+00:00"
---
## HtmlLoadOptions.BlockImportMode property {#htmlloadoptionsblockimportmode-property}

Gets or sets a value that specifies how properties of block-level elements are imported. Default value is Merge.

```csharp
public BlockImportMode BlockImportMode { get; set; }
```

## Examples {#examples}

Shows how properties of block-level elements are imported from HTML-based documents.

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
MemoryStream stream = new MemoryStream(Encoding.UTF8.GetBytes(html));

HtmlLoadOptions loadOptions = new HtmlLoadOptions();
// Set the new mode of import HTML block-level elements.
loadOptions.BlockImportMode = blockImportMode;

Document doc = new Document(stream, loadOptions);
doc.Save(ArtifactsDir + "HtmlLoadOptions.BlockImport.docx");
```

### See Also {#see-also}

* enum [BlockImportMode](../../blockimportmode/)
* class [HtmlLoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
