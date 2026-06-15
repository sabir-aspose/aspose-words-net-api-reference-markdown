---
title: "Password"
second_title: "Aspose.Words for .NET"
description: "Secure your documents with DocSaveOptions! Easily set or retrieve a password for RC4 encryption to protect your sensitive information."
type: docs
url: "/net/aspose.words.saving/docsaveoptions/password/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/docsaveoptions/password/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:50+00:00"
---
## DocSaveOptions.Password property {#docsaveoptionspassword-property}

Gets/sets a password to encrypt document using RC4 encryption method.

```csharp
public string Password { get; set; }
```

## Remarks {#remarks}

In order to save document without encryption this property should be `null` or empty string.

## Examples {#examples}

Shows how to set save options for older Microsoft Word formats.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Write("Hello world!");

DocSaveOptions options = new DocSaveOptions(SaveFormat.Doc);

// Set a password which will protect the loading of the document by Microsoft Word or Aspose.Words.
// Note that this does not encrypt the contents of the document in any way.
options.Password = "MyPassword";

// If the document contains a routing slip, we can preserve it while saving by setting this flag to true.
options.SaveRoutingSlip = true;

doc.Save(ArtifactsDir + "DocSaveOptions.SaveAsDoc.doc", options);

// To be able to load the document,
// we will need to apply the password we specified in the DocSaveOptions object in a LoadOptions object.
Assert.Throws<IncorrectPasswordException>(() => doc = new Document(ArtifactsDir + "DocSaveOptions.SaveAsDoc.doc"));

LoadOptions loadOptions = new LoadOptions("MyPassword");
doc = new Document(ArtifactsDir + "DocSaveOptions.SaveAsDoc.doc", loadOptions);

Assert.That(doc.GetText().Trim(), Is.EqualTo("Hello world!"));
```

### See Also {#see-also}

* class [DocSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
