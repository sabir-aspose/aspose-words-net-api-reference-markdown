---
title: "ClearQuickStyleGallery"
second_title: "Aspose.Words for .NET"
description: "Effortlessly clear styles from your Quick Style Gallery with StyleCollection's ClearQuickStyleGallery method. Simplify your design process today!"
type: docs
url: "/net/aspose.words/stylecollection/clearquickstylegallery/"
source_url: "https://reference.aspose.com/words/net/aspose.words/stylecollection/clearquickstylegallery/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:10+00:00"
---
## StyleCollection.ClearQuickStyleGallery method {#stylecollectionclearquickstylegallery-method}

Removes all styles from the Quick Style Gallery panel.

```csharp
public void ClearQuickStyleGallery()
```

## Examples {#examples}

Shows how to remove styles from Style Gallery panel.

```csharp
Document doc = new Document();
// Note that remove styles work only with DOCX format for now.
doc.Styles.ClearQuickStyleGallery();

doc.Save(ArtifactsDir + "Styles.RemoveStylesFromStyleGallery.docx");
```

### See Also {#see-also}

* class [StyleCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
