---
title: "HeadersFooters"
second_title: "Aspose.Words for .NET"
description: "Access and manage section headers and footers effortlessly with our intuitive property feature. Enhance document organization and presentation today!"
type: docs
url: "/net/aspose.words/section/headersfooters/"
source_url: "https://reference.aspose.com/words/net/aspose.words/section/headersfooters/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:10+00:00"
---
## Section.HeadersFooters property {#sectionheadersfooters-property}

Provides access to the headers and footers nodes of the section.

```csharp
public HeaderFooterCollection HeadersFooters { get; }
```

## Examples {#examples}

Shows how to delete all footers from a document.

```csharp
Document doc = new Document(MyDir + "Header and footer types.docx");

// Iterate through each section and remove footers of every kind.
foreach (Section section in doc.OfType<Section>())
{
    // There are three kinds of footer and header types.
    // 1 -  The "First" header/footer, which only appears on the first page of a section.
    HeaderFooter footer = section.HeadersFooters[HeaderFooterType.FooterFirst];
    footer?.Remove();

    // 2 -  The "Primary" header/footer, which appears on odd pages.
    footer = section.HeadersFooters[HeaderFooterType.FooterPrimary];
    footer?.Remove();

    // 3 -  The "Even" header/footer, which appears on even pages. 
    footer = section.HeadersFooters[HeaderFooterType.FooterEven];
    footer?.Remove();

    Assert.That(section.HeadersFooters.Count(hf => !((HeaderFooter)hf).IsHeader), Is.EqualTo(0));
}

doc.Save(ArtifactsDir + "HeaderFooter.RemoveFooters.docx");
```

Shows how to replace text in a document’s footer.

```csharp
Document doc = new Document(MyDir + "Footer.docx");

HeaderFooterCollection headersFooters = doc.FirstSection.HeadersFooters;
HeaderFooter footer = headersFooters[HeaderFooterType.FooterPrimary];

FindReplaceOptions options = new FindReplaceOptions
{
    MatchCase = false,
    FindWholeWordsOnly = false
};

int currentYear = DateTime.Now.Year;
footer.Range.Replace("(C) 2006 Aspose Pty Ltd.", $"Copyright (C) {currentYear} by Aspose Pty Ltd.", options);

doc.Save(ArtifactsDir + "HeaderFooter.ReplaceText.docx");
```

### See Also {#see-also}

* class [HeaderFooterCollection](../../headerfootercollection/)
* class [Section](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
