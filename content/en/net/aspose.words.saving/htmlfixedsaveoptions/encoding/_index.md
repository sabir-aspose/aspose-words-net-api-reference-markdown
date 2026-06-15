---
title: "Encoding"
second_title: "Aspose.Words for .NET"
description: "Discover the HtmlFixedSaveOptions Encoding property for seamless HTML exports. Easily set UTF-8 encoding with BOM for optimal data integrity."
type: docs
url: "/net/aspose.words.saving/htmlfixedsaveoptions/encoding/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/htmlfixedsaveoptions/encoding/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:31+00:00"
---
## HtmlFixedSaveOptions.Encoding property {#htmlfixedsaveoptionsencoding-property}

Specifies the encoding to use when exporting to HTML. Default value is `new UTF8Encoding(true)` (UTF-8 with BOM).

```csharp
public Encoding Encoding { get; set; }
```

## Examples {#examples}

Shows how to set which encoding to use while exporting a document to HTML.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Writeln("Hello World!");

// The default encoding is UTF-8. If we want to represent our document using a different encoding,
// we can use a SaveOptions object to set a specific encoding.
HtmlFixedSaveOptions htmlFixedSaveOptions = new HtmlFixedSaveOptions
{
    Encoding = Encoding.ASCII
};

Assert.That(htmlFixedSaveOptions.Encoding.EncodingName, Is.EqualTo("US-ASCII"));

doc.Save(ArtifactsDir + "HtmlFixedSaveOptions.UseEncoding.html", htmlFixedSaveOptions);
```

### See Also {#see-also}

* class [HtmlFixedSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
