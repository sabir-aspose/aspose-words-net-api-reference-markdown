---
title: "IDocumentProcessorPlugin"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words IDocumentProcessorPlugin interface to enhance your document processing with powerful external plugins for seamless integration."
type: docs
url: "/net/aspose.words/idocumentprocessorplugin/"
source_url: "https://reference.aspose.com/words/net/aspose.words/idocumentprocessorplugin/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:09:22+00:00"
---
## IDocumentProcessorPlugin interface {#idocumentprocessorplugin-interface}

Defines an interface for external document processor plugin.

```csharp
public interface IDocumentProcessorPlugin
```

## Methods {#methods}

| Name | Description |
| --- | --- |
| [Append](../../aspose.words/idocumentprocessorplugin/append/)(*Stream, [LoadOptions](../../aspose.words.loading/loadoptions/)*) | Append the document loading it with the specified load options. |
| [Load](../../aspose.words/idocumentprocessorplugin/load/)(*Stream, [LoadOptions](../../aspose.words.loading/loadoptions/)*) | Load the document using the specified load options. |
| [Save](../../aspose.words/idocumentprocessorplugin/save/)(*Stream, [SaveOptions](../../aspose.words.saving/saveoptions/)*) | Save the document loaded by [`Load`](./load/) method to the output stream using the specified save options. |
| [SetImageWatermark](../../aspose.words/idocumentprocessorplugin/setimagewatermark/)(*Stream, [ImageWatermarkOptions](../imagewatermarkoptions/)*) | Adds image watermark on each page of the document loaded by [`Load`](./load/) method. |
| [SetTextWatermark](../../aspose.words/idocumentprocessorplugin/settextwatermark/)(*string, [TextWatermarkOptions](../textwatermarkoptions/)*) | Adds text watermark on each page of the document loaded by [`Load`](./load/) method. |
| [ToDocument](../../aspose.words/idocumentprocessorplugin/todocument/)() | Parses the document loaded by [`Load`](./load/) method into [`Document`](../document/) object. |
| [ToPages](../../aspose.words/idocumentprocessorplugin/topages/)(*[FixedPageSaveOptions](../../aspose.words.saving/fixedpagesaveoptions/)*) | Saves each page of the document loaded by [`Load`](./load/) method using the specified fixed page save options. |

### See Also {#see-also}

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
