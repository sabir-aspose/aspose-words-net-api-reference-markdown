---
title: "FormsDesign"
second_title: "Aspose.Words for .NET"
description: "Discover how ViewOptions FormsDesign enhances your document experience by toggling forms design mode for seamless editing and customization."
type: docs
url: "/net/aspose.words.settings/viewoptions/formsdesign/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/viewoptions/formsdesign/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:57:35+00:00"
---
## ViewOptions.FormsDesign property {#viewoptionsformsdesign-property}

Specifies whether the document is in forms design mode.

```csharp
public bool FormsDesign { get; set; }
```

## Remarks {#remarks}

Currently works only for documents in WordML format.

## Examples {#examples}

Shows how to enable/disable forms design mode.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world!");

// Set the "FormsDesign" property to "false" to keep forms design mode disabled.
// Set the "FormsDesign" property to "true" to enable forms design mode.
doc.ViewOptions.FormsDesign = useFormsDesign;

doc.Save(ArtifactsDir + "ViewOptions.FormsDesign.xml");

Assert.That(File.ReadAllText(ArtifactsDir + "ViewOptions.FormsDesign.xml").Contains("<w:formsDesign />"), Is.EqualTo(useFormsDesign));
```

### See Also {#see-also}

* class [ViewOptions](../)
* namespace [Aspose.Words.Settings](../../../aspose.words.settings/)
* assembly [Aspose.Words](../../../)
