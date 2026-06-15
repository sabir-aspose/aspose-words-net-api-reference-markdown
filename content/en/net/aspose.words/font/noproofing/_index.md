---
title: "NoProofing"
second_title: "Aspose.Words for .NET"
description: "Discover Font NoProofing. Prevent spell check on formatted text for cleaner designs. Enhance your documents with precision and professionalism!"
type: docs
url: "/net/aspose.words/font/noproofing/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/noproofing/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:17+00:00"
---
## Font.NoProofing property {#fontnoproofing-property}

True when the formatted characters are not to be spell checked.

```csharp
public bool NoProofing { get; set; }
```

## Examples {#examples}

Shows how to prevent text from being spell checked by Microsoft Word.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Normally, Microsoft Word emphasizes spelling errors with a jagged red underline.
// We can un-set the "NoProofing" flag to create a portion of text that
// bypasses the spell checker while completely disabling it.
builder.Font.NoProofing = true;

builder.Writeln("Proofing has been disabled, so these spelking errrs will not display red lines underneath.");

doc.Save(ArtifactsDir + "Font.NoProofing.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
