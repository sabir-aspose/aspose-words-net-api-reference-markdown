---
title: "RubyText"
second_title: "Aspose.Words for .NET"
description: "Discover the PhoneticGuide RubyText property to access and enhance ruby text for improved phonetic clarity in your applications."
type: docs
url: "/net/aspose.words/phoneticguide/rubytext/"
source_url: "https://reference.aspose.com/words/net/aspose.words/phoneticguide/rubytext/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:09+00:00"
---
## PhoneticGuide.RubyText property {#phoneticguiderubytext-property}

Gets ruby text of the phonetic guide.

```csharp
public string RubyText { get; }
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

* class [PhoneticGuide](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
