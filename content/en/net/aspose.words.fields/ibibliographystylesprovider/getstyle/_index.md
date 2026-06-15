---
title: "GetStyle"
second_title: "Aspose.Words for .NET"
description: "Discover the IBibliographyStylesProvider GetStyle method to effortlessly retrieve and customize your bibliography styles for enhanced academic writing."
type: docs
url: "/net/aspose.words.fields/ibibliographystylesprovider/getstyle/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/ibibliographystylesprovider/getstyle/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:36:57+00:00"
---
## IBibliographyStylesProvider.GetStyle method {#ibibliographystylesprovidergetstyle-method}

Returns bibliography style.

```csharp
public Stream GetStyle(string styleFileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| styleFileName | String | The bibliography style file name. |

### Return Value {#return-value}

The Stream with bibliography style XSLT stylesheet.

## Remarks {#remarks}

The implementation should return `null` to indicate that the MS Word version of specified style should be used.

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

* interface [IBibliographyStylesProvider](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
