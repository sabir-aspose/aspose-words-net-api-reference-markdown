---
title: "RtfLoadOptions"
second_title: "Aspose.Words for .NET"
description: "Discover the RtfLoadOptions constructor that effortlessly initializes your class with default values, enhancing your coding efficiency and productivity."
type: docs
url: "/net/aspose.words.loading/rtfloadoptions/rtfloadoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/rtfloadoptions/rtfloadoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:28+00:00"
---
## RtfLoadOptions constructor {#rtfloadoptions-constructor}

Initializes a new instance of this class with default values.

```csharp
public RtfLoadOptions()
```

## Examples {#examples}

Shows how to detect UTF-8 characters while loading an RTF document.

```csharp
// Create an "RtfLoadOptions" object to modify how we load an RTF document.
RtfLoadOptions loadOptions = new RtfLoadOptions();

// Set the "RecognizeUtf8Text" property to "false" to assume that the document uses the ISO 8859-1 charset
// and loads every character in the document.
// Set the "RecognizeUtf8Text" property to "true" to parse any variable-length characters that may occur in the text.
loadOptions.RecognizeUtf8Text = recognizeUtf8Text;

Document doc = new Document(MyDir + "UTF-8 characters.rtf", loadOptions);

Assert.That(doc.FirstSection.Body.GetText().Trim(), Is.EqualTo(recognizeUtf8Text
        ? "“John Doe´s list of currency symbols”™\r" +
          "€, ¢, £, ¥, ¤"
        : "â€œJohn DoeÂ´s list of currency symbolsâ€\u009dâ„¢\r" +
          "â‚¬, Â¢, Â£, Â¥, Â¤"));
```

### See Also {#see-also}

* class [RtfLoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
