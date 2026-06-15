---
title: "IsPhoneticGuide"
second_title: "Aspose.Words for .NET"
description: "Discover IsPhoneticGuide, a powerful tool that determines if a run serves as a phonetic guide, enhancing your text's clarity and readability."
type: docs
url: "/net/aspose.words/run/isphoneticguide/"
source_url: "https://reference.aspose.com/words/net/aspose.words/run/isphoneticguide/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:54+00:00"
---
## Run.IsPhoneticGuide property {#runisphoneticguide-property}

Gets a boolean value indicating either the run is a phonetic guide.

```csharp
public bool IsPhoneticGuide { get; }
```

## Examples {#examples}

Shows how to get properties of the phonetic guide.

```csharp
Document doc = new Document(MyDir + "Phonetic guide.docx");

RunCollection runs = doc.FirstSection.Body.FirstParagraph.Runs;
// Use phonetic guide in the Asian text.
Assert.That(runs[0].IsPhoneticGuide, Is.EqualTo(true));
Assert.That(runs[0].PhoneticGuide.BaseText, Is.EqualTo("base"));
Assert.That(runs[0].PhoneticGuide.RubyText, Is.EqualTo("ruby"));
```

### See Also {#see-also}

* class [Run](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
