---
title: "Clone"
second_title: "Aspose.Words for .NET"
description: "Effortlessly duplicate sections with our Section Clone method. Streamline your workflow and enhance productivity with this powerful tool!"
type: docs
url: "/net/aspose.words/section/clone/"
source_url: "https://reference.aspose.com/words/net/aspose.words/section/clone/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:07+00:00"
---
## Section.Clone method {#sectionclone-method}

Creates a duplicate of this section.

```csharp
public Section Clone()
```

## Examples {#examples}

Shows how to add and remove sections in a document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("Section 1");
builder.InsertBreak(BreakType.SectionBreakNewPage);
builder.Write("Section 2");

Assert.That(doc.GetText().Trim(), Is.EqualTo("Section 1\x000cSection 2"));

// Delete the first section from the document.
doc.Sections.RemoveAt(0);

Assert.That(doc.GetText().Trim(), Is.EqualTo("Section 2"));

// Append a copy of what is now the first section to the end of the document.
int lastSectionIdx = doc.Sections.Count - 1;
Section newSection = doc.Sections[lastSectionIdx].Clone();
doc.Sections.Add(newSection);

Assert.That(doc.GetText().Trim(), Is.EqualTo("Section 2\x000cSection 2"));
```

### See Also {#see-also}

* class [Section](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
