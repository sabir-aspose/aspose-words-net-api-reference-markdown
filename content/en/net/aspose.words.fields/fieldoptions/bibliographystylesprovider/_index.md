---
title: "BibliographyStylesProvider"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldOptions BibliographyStylesProvider property for customizable bibliography styles, enhancing your FieldBibliography and FieldCitation fields."
type: docs
url: "/net/aspose.words.fields/fieldoptions/bibliographystylesprovider/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldoptions/bibliographystylesprovider/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:33:40+00:00"
---
## FieldOptions.BibliographyStylesProvider property {#fieldoptionsbibliographystylesprovider-property}

Gets or sets a provider that returns a bibliography style for the [`FieldBibliography`](../../fieldbibliography/) and [`FieldCitation`](../../fieldcitation/) fields.

```csharp
public IBibliographyStylesProvider BibliographyStylesProvider { get; set; }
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

* interface [IBibliographyStylesProvider](../../ibibliographystylesprovider/)
* class [FieldOptions](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
