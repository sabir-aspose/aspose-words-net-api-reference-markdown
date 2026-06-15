---
title: "PhoneticGuide"
second_title: "Aspose.Words for .NET"
description: "Unlock seamless pronunciation with PhoneticGuide. Enhance your language skills and communication by accessing personalized phonetic insights."
type: docs
url: "/net/aspose.words/run/phoneticguide/"
source_url: "https://reference.aspose.com/words/net/aspose.words/run/phoneticguide/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:55+00:00"
---
## Run.PhoneticGuide property {#runphoneticguide-property}

Gets a `PhoneticGuide` object.

```csharp
public PhoneticGuide PhoneticGuide { get; }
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

* class [PhoneticGuide](../../phoneticguide/)
* class [Run](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
