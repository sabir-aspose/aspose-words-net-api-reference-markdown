---
title: "PlainTextDocument"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.PlainTextDocument class to effortlessly extract and utilize plaintext from your documents for enhanced readability and processing."
type: docs
url: "/net/aspose.words/plaintextdocument/"
source_url: "https://reference.aspose.com/words/net/aspose.words/plaintextdocument/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:11+00:00"
---
## PlainTextDocument class {#plaintextdocument-class}

Allows to extract plain-text representation of the document’s content.

To learn more, visit the [Working with Text Document](https://docs.aspose.com/words/net/working-with-text-document/) documentation article.

```csharp
public class PlainTextDocument
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [PlainTextDocument](plaintextdocument/#constructor)(*Stream*) | Creates a plain text document from a stream. Automatically detects the file format. |
| [PlainTextDocument](plaintextdocument/#constructor_2)(*string*) | Creates a plain text document from a file. Automatically detects the file format. |
| [PlainTextDocument](plaintextdocument/#constructor_1)(*Stream, [LoadOptions](../../aspose.words.loading/loadoptions/)*) | Creates a plain text document from a stream. Allows to specify additional options such as an encryption password. |
| [PlainTextDocument](plaintextdocument/#constructor_3)(*string, [LoadOptions](../../aspose.words.loading/loadoptions/)*) | Creates a plain text document from a file. Allows to specify additional options such as an encryption password. |

## Properties {#properties}

| Name | Description |
| --- | --- |
| [BuiltInDocumentProperties](../../aspose.words/plaintextdocument/builtindocumentproperties/) { get; } | Gets [`BuiltInDocumentProperties`](./builtindocumentproperties/) of the document. |
| [CustomDocumentProperties](../../aspose.words/plaintextdocument/customdocumentproperties/) { get; } | Gets [`CustomDocumentProperties`](./customdocumentproperties/) of the document. |
| [Text](../../aspose.words/plaintextdocument/text/) { get; } | Gets textual content of the document concatenated as a string. |

## Examples {#examples}

Shows how to load the contents of a Microsoft Word document in plaintext.

```csharp
Document doc = new Document(); 
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world!");

doc.Save(ArtifactsDir + "PlainTextDocument.Load.docx");

PlainTextDocument plaintext = new PlainTextDocument(ArtifactsDir + "PlainTextDocument.Load.docx");

Assert.That(plaintext.Text.Trim(), Is.EqualTo("Hello world!"));
```

### See Also {#see-also}

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
