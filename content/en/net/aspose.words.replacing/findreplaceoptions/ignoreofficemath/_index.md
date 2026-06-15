---
title: "IgnoreOfficeMath"
second_title: "Aspose.Words for .NET"
description: "Skip OfficeMath text during find-and-replace operations with IgnoreOfficeMath to simplify content updates."
type: docs
url: "/net/aspose.words.replacing/findreplaceoptions/ignoreofficemath/"
source_url: "https://reference.aspose.com/words/net/aspose.words.replacing/findreplaceoptions/ignoreofficemath/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:38+00:00"
---
## FindReplaceOptions.IgnoreOfficeMath property {#findreplaceoptionsignoreofficemath-property}

Gets or sets a boolean value indicating either to ignore text inside OfficeMath/>. The default value is `true`.

```csharp
public bool IgnoreOfficeMath { get; set; }
```

## Examples {#examples}

Shows how to find and replace text within OfficeMath.

```csharp
Document doc = new Document(MyDir + "Office math.docx");

Assert.That(doc.FirstSection.Body.FirstParagraph.GetText().Trim(), Is.EqualTo("i+b-c≥iM+bM-cM"));

FindReplaceOptions options = new FindReplaceOptions();
options.IgnoreOfficeMath = isIgnoreOfficeMath;
doc.Range.Replace("b", "x", options);

if (isIgnoreOfficeMath)
    Assert.That(doc.FirstSection.Body.FirstParagraph.GetText().Trim(), Is.EqualTo("i+b-c≥iM+bM-cM"));
else
    Assert.That(doc.FirstSection.Body.FirstParagraph.GetText().Trim(), Is.EqualTo("i+x-c≥iM+xM-cM"));
```

### See Also {#see-also}

* class [FindReplaceOptions](../)
* namespace [Aspose.Words.Replacing](../../../aspose.words.replacing/)
* assembly [Aspose.Words](../../../)
