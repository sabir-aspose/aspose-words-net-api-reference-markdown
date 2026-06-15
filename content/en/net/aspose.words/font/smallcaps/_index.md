---
title: "SmallCaps"
second_title: "Aspose.Words for .NET"
description: "Discover the Font SmallCaps property. Easily format text in small capital letters for enhanced readability and a stylish look in your designs."
type: docs
url: "/net/aspose.words/font/smallcaps/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/smallcaps/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:24+00:00"
---
## Font.SmallCaps property {#fontsmallcaps-property}

True if the font is formatted as small capital letters.

```csharp
public bool SmallCaps { get; set; }
```

## Examples {#examples}

Shows how to format a run to display its contents in capitals.

```csharp
Document doc = new Document();
Paragraph para = (Paragraph)doc.GetChild(NodeType.Paragraph, 0, true);

// There are two ways of getting a run to display its lowercase text in uppercase without changing the contents.
// 1 -  Set the AllCaps flag to display all characters in regular capitals:
Run run = new Run(doc, "all capitals");
run.Font.AllCaps = true;
para.AppendChild(run);

para = (Paragraph)para.ParentNode.AppendChild(new Paragraph(doc));

// 2 -  Set the SmallCaps flag to display all characters in small capitals:
// If a character is lower case, it will appear in its upper case form
// but will have the same height as the lower case (the font's x-height).
// Characters that were in upper case originally will look the same.
run = new Run(doc, "Small Capitals");
run.Font.SmallCaps = true;
para.AppendChild(run);

doc.Save(ArtifactsDir + "Font.Caps.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
