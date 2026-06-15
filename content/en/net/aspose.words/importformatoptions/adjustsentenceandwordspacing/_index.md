---
title: "AdjustSentenceAndWordSpacing"
second_title: "Aspose.Words for .NET"
description: "Discover the ImportFormatOptions AdjustSentenceAndWordSpacing property. Easily control automatic sentence and word spacing for improved text clarity."
type: docs
url: "/net/aspose.words/importformatoptions/adjustsentenceandwordspacing/"
source_url: "https://reference.aspose.com/words/net/aspose.words/importformatoptions/adjustsentenceandwordspacing/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:09:41+00:00"
---
## ImportFormatOptions.AdjustSentenceAndWordSpacing property {#importformatoptionsadjustsentenceandwordspacing-property}

Gets or sets a boolean value that specifies whether to adjust sentence and word spacing automatically. The default value is `false`.

```csharp
public bool AdjustSentenceAndWordSpacing { get; set; }
```

## Examples {#examples}

Shows how to adjust sentence and word spacing automatically.

```csharp
Document srcDoc = new Document();
Document dstDoc = new Document();

DocumentBuilder builder = new DocumentBuilder(srcDoc);
builder.Write("Dolor sit amet.");

builder = new DocumentBuilder(dstDoc);
builder.Write("Lorem ipsum.");

ImportFormatOptions options = new ImportFormatOptions() { AdjustSentenceAndWordSpacing = true };
builder.InsertDocument(srcDoc, ImportFormatMode.UseDestinationStyles, options);

Assert.That(dstDoc.FirstSection.Body.FirstParagraph.GetText().Trim(), Is.EqualTo("Lorem ipsum. Dolor sit amet."));
```

### See Also {#see-also}

* class [ImportFormatOptions](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
