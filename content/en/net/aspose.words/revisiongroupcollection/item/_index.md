---
title: "Item"
second_title: "Aspose.Words for .NET"
description: "Access specific revision groups effortlessly with the RevisionGroupCollection Item property. Enhance your data management with precise indexing."
type: docs
url: "/net/aspose.words/revisiongroupcollection/item/"
source_url: "https://reference.aspose.com/words/net/aspose.words/revisiongroupcollection/item/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:49+00:00"
---
## RevisionGroupCollection indexer {#revisiongroupcollection-indexer}

Returns a revision group at the specified index.

```csharp
public RevisionGroup this[int index] { get; }
```

## Examples {#examples}

Shows how to get a group of revisions in a document.

```csharp
Document doc = new Document(MyDir + "Revisions.docx");

RevisionGroup revisionGroup = doc.Revisions.Groups[0];
```

### See Also {#see-also}

* class [RevisionGroup](../../revisiongroup/)
* class [RevisionGroupCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
