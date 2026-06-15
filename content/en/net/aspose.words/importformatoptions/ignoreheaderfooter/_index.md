---
title: "IgnoreHeaderFooter"
second_title: "Aspose.Words for .NET"
description: "Discover the ImportFormatOptions IgnoreHeaderFooter property, control header/footer formatting in KeepSourceFormatting mode. Simplify your document imports today!"
type: docs
url: "/net/aspose.words/importformatoptions/ignoreheaderfooter/"
source_url: "https://reference.aspose.com/words/net/aspose.words/importformatoptions/ignoreheaderfooter/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:09:44+00:00"
---
## ImportFormatOptions.IgnoreHeaderFooter property {#importformatoptionsignoreheaderfooter-property}

Gets or sets a boolean value that specifies that source formatting of headers/footers content ignored if KeepSourceFormatting mode is used. The default value is `true`.

```csharp
public bool IgnoreHeaderFooter { get; set; }
```

## Examples {#examples}

Shows how to specifies ignoring or not source formatting of headers/footers content.

```csharp
Document dstDoc = new Document(MyDir + "Document.docx");
Document srcDoc = new Document(MyDir + "Header and footer types.docx");

// If 'IgnoreHeaderFooter' is false then the original formatting for header/footer content
// from "Header and footer types.docx" will be used.
// If 'IgnoreHeaderFooter' is true then the formatting for header/footer content
// from "Document.docx" will be used.
ImportFormatOptions importFormatOptions = new ImportFormatOptions();
importFormatOptions.IgnoreHeaderFooter = false;

dstDoc.AppendDocument(srcDoc, ImportFormatMode.KeepSourceFormatting, importFormatOptions);

dstDoc.Save(ArtifactsDir + "DocumentBuilder.DoNotIgnoreHeaderFooter.docx");
```

### See Also {#see-also}

* class [ImportFormatOptions](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
