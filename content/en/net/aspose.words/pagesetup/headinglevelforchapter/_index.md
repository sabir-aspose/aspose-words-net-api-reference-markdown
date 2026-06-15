---
title: "HeadingLevelForChapter"
second_title: "Aspose.Words for .NET"
description: "Discover the PageSetup HeadingLevelForChapter property to easily customize chapter title styles in your document for enhanced readability and professionalism."
type: docs
url: "/net/aspose.words/pagesetup/headinglevelforchapter/"
source_url: "https://reference.aspose.com/words/net/aspose.words/pagesetup/headinglevelforchapter/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:33+00:00"
---
## PageSetup.HeadingLevelForChapter property {#pagesetupheadinglevelforchapter-property}

Gets or sets the heading level style that is applied to the chapter titles in the document.

```csharp
public int HeadingLevelForChapter { get; set; }
```

## Remarks {#remarks}

Can be a number from 0 through 9. 0 means no chapter number if applied to page number.

Before you can create page numbers that include chapter numbers, the document headings must have a numbered outline format applied.

## Examples {#examples}

Shows how to work with page chapters.

```csharp
Document doc = new Document(MyDir + "Big document.docx");

PageSetup pageSetup = doc.FirstSection.PageSetup;

pageSetup.PageNumberStyle = NumberStyle.UppercaseRoman;
pageSetup.ChapterPageSeparator = Aspose.Words.ChapterPageSeparator.Colon;
pageSetup.HeadingLevelForChapter = 1;
```

### See Also {#see-also}

* class [PageSetup](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
