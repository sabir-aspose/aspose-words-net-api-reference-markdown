---
title: "BuiltInDocumentProperties"
second_title: "Aspose.Words for .NET"
description: "Discover the PlainTextDocument BuiltInDocumentProperties property to easily access and manage essential document metadata for enhanced document organization."
type: docs
url: "/net/aspose.words/plaintextdocument/builtindocumentproperties/"
source_url: "https://reference.aspose.com/words/net/aspose.words/plaintextdocument/builtindocumentproperties/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:12+00:00"
---
## PlainTextDocument.BuiltInDocumentProperties property {#plaintextdocumentbuiltindocumentproperties-property}

Gets `BuiltInDocumentProperties` of the document.

```csharp
public BuiltInDocumentProperties BuiltInDocumentProperties { get; }
```

## Examples {#examples}

Shows how to load the contents of a Microsoft Word document in plaintext and then access the original document’s built-in properties.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Writeln("Hello world!");
doc.BuiltInDocumentProperties.Author = "John Doe";

doc.Save(ArtifactsDir + "PlainTextDocument.BuiltInProperties.docx");

PlainTextDocument plaintext = new PlainTextDocument(ArtifactsDir + "PlainTextDocument.BuiltInProperties.docx");

Assert.That(plaintext.Text.Trim(), Is.EqualTo("Hello world!"));
Assert.That(plaintext.BuiltInDocumentProperties.Author, Is.EqualTo("John Doe"));
```

### See Also {#see-also}

* class [BuiltInDocumentProperties](../../../aspose.words.properties/builtindocumentproperties/)
* class [PlainTextDocument](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
