---
title: "AdvancedOptions"
second_title: "Aspose.Words for .NET"
description: "Discover CompareOptions AdvancedOptions to enhance your comparisons. Achieve precise results with tailored settings for optimal output."
type: docs
url: "/net/aspose.words.comparing/compareoptions/advancedoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.comparing/compareoptions/advancedoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:12+00:00"
---
## CompareOptions.AdvancedOptions property {#compareoptionsadvancedoptions-property}

Specifies advanced compare options that might help to produce more precise comparison output.

```csharp
public AdvancedCompareOptions AdvancedOptions { get; }
```

## Examples {#examples}

Shows how to compare documents ignoring DML unique ID.

```csharp
Document docA = new Document(MyDir + "DML unique ID original.docx");
Document docB = new Document(MyDir + "DML unique ID compare.docx");

// By default, Aspose.Words do not ignore DML's unique ID, and the revisions count was 2.
// If we are ignoring DML's unique ID, and revisions count were 0.
CompareOptions compareOptions = new CompareOptions();
compareOptions.AdvancedOptions.IgnoreDmlUniqueId = isIgnoreDmlUniqueId;

docA.Compare(docB, "Aspose.Words", DateTime.Now, compareOptions);

Assert.That(docA.Revisions.Count, Is.EqualTo(isIgnoreDmlUniqueId ? 1 : 3));
```

### See Also {#see-also}

* class [AdvancedCompareOptions](../../advancedcompareoptions/)
* class [CompareOptions](../)
* namespace [Aspose.Words.Comparing](../../../aspose.words.comparing/)
* assembly [Aspose.Words](../../../)
