---
title: "Granularity"
second_title: "Aspose.Words for .NET"
description: "Discover the CompareOptions Granularity property, track changes by character or word for precise text editing. Enhance your document control today!"
type: docs
url: "/net/aspose.words.comparing/compareoptions/granularity/"
source_url: "https://reference.aspose.com/words/net/aspose.words.comparing/compareoptions/granularity/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:14+00:00"
---
## CompareOptions.Granularity property {#compareoptionsgranularity-property}

Specifies whether changes are tracked by character or by word.

```csharp
public Granularity Granularity { get; set; }
```

## Remarks {#remarks}

Default value is WordLevel.

## Examples {#examples}

Shows to specify a granularity while comparing documents.

```csharp
Document docA = new Document();
DocumentBuilder builderA = new DocumentBuilder(docA);
builderA.Writeln("Alpha Lorem ipsum dolor sit amet, consectetur adipiscing elit");

Document docB = new Document();
DocumentBuilder builderB = new DocumentBuilder(docB);
builderB.Writeln("Lorems ipsum dolor sit amet consectetur - \"adipiscing\" elit");

// Specify whether changes are tracking
// by character ('Granularity.CharLevel'), or by word ('Granularity.WordLevel').
CompareOptions compareOptions = new CompareOptions();
compareOptions.Granularity = granularity;

docA.Compare(docB, "author", DateTime.Now, compareOptions);

// The first document's collection of revision groups contains all the differences between documents.
RevisionGroupCollection groups = docA.Revisions.Groups;
Assert.That(groups.Count, Is.EqualTo(5));
```

### See Also {#see-also}

* enum [Granularity](../../granularity/)
* class [CompareOptions](../)
* namespace [Aspose.Words.Comparing](../../../aspose.words.comparing/)
* assembly [Aspose.Words](../../../)
