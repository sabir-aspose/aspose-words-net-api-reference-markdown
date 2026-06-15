---
title: "MergePastedLists"
second_title: "Aspose.Words for .NET"
description: "Control list merging with the ImportFormatOptions MergePastedLists property. Easily manage pasted lists to enhance document formatting. Default, false."
type: docs
url: "/net/aspose.words/importformatoptions/mergepastedlists/"
source_url: "https://reference.aspose.com/words/net/aspose.words/importformatoptions/mergepastedlists/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:09:47+00:00"
---
## ImportFormatOptions.MergePastedLists property {#importformatoptionsmergepastedlists-property}

Gets or sets a boolean value that specifies whether pasted lists will be merged with surrounding lists. The default value is `false`.

```csharp
public bool MergePastedLists { get; set; }
```

## Examples {#examples}

Shows how to merge lists from a documents.

```csharp
Document srcDoc = new Document(MyDir + "List item.docx");
Document dstDoc = new Document(MyDir + "List destination.docx");

ImportFormatOptions options = new ImportFormatOptions { MergePastedLists = true };

// Set the "MergePastedLists" property to "true" pasted lists will be merged with surrounding lists.
dstDoc.AppendDocument(srcDoc, ImportFormatMode.UseDestinationStyles, options);

dstDoc.Save(ArtifactsDir + "Document.MergePastedLists.docx");
```

### See Also {#see-also}

* class [ImportFormatOptions](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
