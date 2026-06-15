---
title: "ClearContent"
second_title: "Aspose.Words for .NET"
description: "Effortlessly clear sections with the ClearContent method. Enhance your workflow and improve content management efficiency today!"
type: docs
url: "/net/aspose.words/section/clearcontent/"
source_url: "https://reference.aspose.com/words/net/aspose.words/section/clearcontent/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:05+00:00"
---
## Section.ClearContent method {#sectionclearcontent-method}

Clears the section.

```csharp
public void ClearContent()
```

## Remarks {#remarks}

The text of [`Body`](../body/) is cleared, only one empty paragraph is left that represents the section break.

The text of all headers and footers is cleared, but [`HeaderFooter`](../../headerfooter/) objects themselves are not removed.

## Examples {#examples}

Shows how to clear the contents of a section.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("Hello world!");

Assert.That(doc.GetText().Trim(), Is.EqualTo("Hello world!"));
Assert.That(doc.FirstSection.Body.Paragraphs.Count, Is.EqualTo(1));

// Running the "ClearContent" method will remove all the section contents
// but leave a blank paragraph to add content again.
doc.FirstSection.ClearContent();

Assert.That(doc.GetText().Trim(), Is.EqualTo(string.Empty));
Assert.That(doc.FirstSection.Body.Paragraphs.Count, Is.EqualTo(1));
```

### See Also {#see-also}

* class [Section](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
