---
title: "BibliographyStyle"
second_title: "Aspose.Words for .NET"
description: "Discover the BibliographyStyle property easily manage and customize your bibliography's active style for enhanced organization and presentation."
type: docs
url: "/net/aspose.words.bibliography/bibliography/bibliographystyle/"
source_url: "https://reference.aspose.com/words/net/aspose.words.bibliography/bibliography/bibliographystyle/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:13:16+00:00"
---
## Bibliography.BibliographyStyle property {#bibliographybibliographystyle-property}

Gets or sets a string that represents the name of the active style to use for a bibliography.

```csharp
public string BibliographyStyle { get; set; }
```

## Examples {#examples}

Shows how to override built-in styles or provide custom one.

```csharp
Document doc = new Document(MyDir + "Bibliography.docx");

// If the document already has a style you can change it with the following code:
// doc.Bibliography.BibliographyStyle = "Bibliography custom style.xsl";

doc.FieldOptions.BibliographyStylesProvider = new BibliographyStylesProvider();
doc.UpdateFields();

doc.Save(ArtifactsDir + "Field.ChangeBibliographyStyles.docx");
```

Shows how to override built-in styles or provide custom one (BibliographyStylesProvider).

```csharp
public class BibliographyStylesProvider : IBibliographyStylesProvider
{
    Stream IBibliographyStylesProvider.GetStyle(string styleFileName)
    {
        return File.OpenRead(MyDir + "Bibliography custom style.xsl");
    }
}
```

### See Also {#see-also}

* class [Bibliography](../)
* namespace [Aspose.Words.Bibliography](../../../aspose.words.bibliography/)
* assembly [Aspose.Words](../../../)
