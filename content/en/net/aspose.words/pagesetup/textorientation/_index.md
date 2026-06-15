---
title: "TextOrientation"
second_title: "Aspose.Words for .NET"
description: "Discover the PageSetup TextOrientation property to easily set page text direction. Customize your layout with options beyond the default Horizontal."
type: docs
url: "/net/aspose.words/pagesetup/textorientation/"
source_url: "https://reference.aspose.com/words/net/aspose.words/pagesetup/textorientation/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:56+00:00"
---
## PageSetup.TextOrientation property {#pagesetuptextorientation-property}

Allows to specify `TextOrientation` for the whole page. Default value is Horizontal

```csharp
public TextOrientation TextOrientation { get; set; }
```

## Remarks {#remarks}

This property is only supported for MS Word native formats DOCX, WML, RTF and DOC.

## Examples {#examples}

Shows how to set text orientation.

```csharp
Document doc = new Document();

DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world!");

// Set the "TextOrientation" property to "TextOrientation.Upward" to rotate all the text 90 degrees
// to the right so that all left-to-right text now goes top-to-bottom.
PageSetup pageSetup = doc.Sections[0].PageSetup;
pageSetup.TextOrientation = TextOrientation.Upward;

doc.Save(ArtifactsDir + "PageSetup.SetTextOrientation.docx");
```

### See Also {#see-also}

* enum [TextOrientation](../../textorientation/)
* class [PageSetup](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
