---
title: "ZoomPercent"
second_title: "Aspose.Words for .NET"
description: "Adjust the ViewOptions ZoomPercent property to set your document's zoom level between 10-500%. Enhance readability and optimize your viewing experience!"
type: docs
url: "/net/aspose.words.settings/viewoptions/zoompercent/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/viewoptions/zoompercent/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:57:36+00:00"
---
## ViewOptions.ZoomPercent property {#viewoptionszoompercent-property}

Gets or sets the percentage at which you want to view your document.

```csharp
public int ZoomPercent { get; set; }
```

## Remarks {#remarks}

Although Aspose.Words is able to read and write this option, its usage is application-specific. For example MS Word 2013 does not respect the value of this option.

## Examples {#examples}

Shows how to set a custom zoom factor, which older versions of Microsoft Word will apply to a document upon loading.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world!");

doc.ViewOptions.ViewType = ViewType.PageLayout;
doc.ViewOptions.ZoomPercent = 50;

Assert.That(doc.ViewOptions.ZoomType, Is.EqualTo(ZoomType.Custom));
Assert.That(doc.ViewOptions.ZoomType, Is.EqualTo(ZoomType.None));

doc.Save(ArtifactsDir + "ViewOptions.SetZoomPercentage.doc");
```

### See Also {#see-also}

* class [ViewOptions](../)
* namespace [Aspose.Words.Settings](../../../aspose.words.settings/)
* assembly [Aspose.Words](../../../)
