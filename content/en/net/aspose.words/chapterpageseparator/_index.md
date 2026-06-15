---
title: "ChapterPageSeparator"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.ChapterPageSeparator enum to customize chapter and page number separators for enhanced document formatting and clarity."
type: docs
url: "/net/aspose.words/chapterpageseparator/"
source_url: "https://reference.aspose.com/words/net/aspose.words/chapterpageseparator/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:07+00:00"
---
## ChapterPageSeparator enumeration {#chapterpageseparator-enumeration}

Defines the separator character that appears between the chapter and page number.

```csharp
public enum ChapterPageSeparator
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Hyphen | `0` | A colon. |
| Period | `1` | A period. |
| Colon | `2` | A colon. |
| EmDash | `3` | An emphasized dash. |
| EnDash | `4` | A standard dash. |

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

* class [PageSetup](../pagesetup/)
* property [ChapterPageSeparator](../pagesetup/chapterpageseparator/)
* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
