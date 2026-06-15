---
title: "Encoding"
second_title: "Aspose.Words for .NET"
description: "Discover the LoadOptions Encoding property to easily manage HTML TXT or CHM document encoding. Customize your content loading for optimal performance!"
type: docs
url: "/net/aspose.words.loading/loadoptions/encoding/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/loadoptions/encoding/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:00+00:00"
---
## LoadOptions.Encoding property {#loadoptionsencoding-property}

Gets or sets the encoding that will be used to load an HTML, TXT, or CHM document if the encoding is not specified inside the document. Can be `null`. Default is `null`.

```csharp
public Encoding Encoding { get; set; }
```

## Remarks {#remarks}

This property is used only when loading HTML, TXT, or CHM documents.

If encoding is not specified inside the document and this property is `null`, then the system will try to automatically detect the encoding.

## Examples {#examples}

Shows how to set the encoding with which to open a document.

```csharp
LoadOptions loadOptions = new LoadOptions
{
    Encoding = Encoding.ASCII
};

// Load the document while passing the LoadOptions object, then verify the document's contents.
Document doc = new Document(MyDir + "English text.txt", loadOptions);

Assert.That(doc.ToString(SaveFormat.Text).Contains("This is a sample text in English."), Is.True);
```

### See Also {#see-also}

* class [LoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
