---
title: "IgnoreDmlUniqueId"
second_title: "Aspose.Words for .NET"
description: "Discover the AdvancedCompareOptions IgnoreDmlUniqueId property to enhance your DrawingML processing by efficiently managing unique IDs. Optimize your workflow!"
type: docs
url: "/net/aspose.words.comparing/advancedcompareoptions/ignoredmluniqueid/"
source_url: "https://reference.aspose.com/words/net/aspose.words.comparing/advancedcompareoptions/ignoredmluniqueid/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:10+00:00"
---
## AdvancedCompareOptions.IgnoreDmlUniqueId property {#advancedcompareoptionsignoredmluniqueid-property}

Specifies whether to ignore difference in DrawingML unique Id.

```csharp
public bool IgnoreDmlUniqueId { get; set; }
```

## Remarks {#remarks}

Default value is `false`.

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

* class [AdvancedCompareOptions](../)
* namespace [Aspose.Words.Comparing](../../../aspose.words.comparing/)
* assembly [Aspose.Words](../../../)
