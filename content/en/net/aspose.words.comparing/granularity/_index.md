---
title: "Granularity"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Comparing.Granularity enum to effortlessly track document changes with precision. Enhance your document comparison today!"
type: docs
url: "/net/aspose.words.comparing/granularity/"
source_url: "https://reference.aspose.com/words/net/aspose.words.comparing/granularity/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:22+00:00"
---
## Granularity enumeration {#granularity-enumeration}

Specifies the granularity of changes to track when comparing two documents.

```csharp
public enum Granularity
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| CharLevel | `0` | Specifies changes at the character level. |
| WordLevel | `1` | Specifies changes at the word level. |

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

* namespace [Aspose.Words.Comparing](../../aspose.words.comparing/)
* assembly [Aspose.Words](../../)
