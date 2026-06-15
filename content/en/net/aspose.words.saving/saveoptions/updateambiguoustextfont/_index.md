---
title: "UpdateAmbiguousTextFont"
second_title: "Aspose.Words for .NET"
description: "Improve text clarity in PDFs with UpdateAmbiguousTextFont. Ensure accurate font rendering based on character codes for better readability."
type: docs
url: "/net/aspose.words.saving/saveoptions/updateambiguoustextfont/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/saveoptions/updateambiguoustextfont/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:30+00:00"
---
## SaveOptions.UpdateAmbiguousTextFont property {#saveoptionsupdateambiguoustextfont-property}

Determines whether the font attributes will be changed according to the character code being used.

```csharp
public bool UpdateAmbiguousTextFont { get; set; }
```

## Examples {#examples}

Shows how to update the font to match the character code being used.

```csharp
Document doc = new Document(MyDir + "Special symbol.docx");
Run run = doc.FirstSection.Body.FirstParagraph.Runs[0];
Console.WriteLine(run.Text); // ฿
Console.WriteLine(run.Font.Name); // Arial

OoxmlSaveOptions saveOptions = new OoxmlSaveOptions();
saveOptions.UpdateAmbiguousTextFont = true;
doc.Save(ArtifactsDir + "OoxmlSaveOptions.UpdateAmbiguousTextFont.docx", saveOptions);

doc = new Document(ArtifactsDir + "OoxmlSaveOptions.UpdateAmbiguousTextFont.docx");
run = doc.FirstSection.Body.FirstParagraph.Runs[0];
Console.WriteLine(run.Text); // ฿
Console.WriteLine(run.Font.Name); // Angsana New
```

### See Also {#see-also}

* class [SaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
