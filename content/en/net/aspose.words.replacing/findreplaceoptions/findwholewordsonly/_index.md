---
title: "FindWholeWordsOnly"
second_title: "Aspose.Words for .NET"
description: "Discover how the FindWholeWordsOnly property enhances your search with accurate results, ensuring oldValue matches only as a standalone word."
type: docs
url: "/net/aspose.words.replacing/findreplaceoptions/findwholewordsonly/"
source_url: "https://reference.aspose.com/words/net/aspose.words.replacing/findreplaceoptions/findwholewordsonly/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:34+00:00"
---
## FindReplaceOptions.FindWholeWordsOnly property {#findreplaceoptionsfindwholewordsonly-property}

True indicates the oldValue must be a standalone word.

```csharp
public bool FindWholeWordsOnly { get; set; }
```

## Examples {#examples}

Shows how to toggle standalone word-only find-and-replace operations.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Writeln("Jackson will meet you in Jacksonville.");

// We can use a "FindReplaceOptions" object to modify the find-and-replace process.
FindReplaceOptions options = new FindReplaceOptions();

// Set the "FindWholeWordsOnly" flag to "true" to replace the found text if it is not a part of another word.
// Set the "FindWholeWordsOnly" flag to "false" to replace all text regardless of its surroundings.
options.FindWholeWordsOnly = findWholeWordsOnly;

doc.Range.Replace("Jackson", "Louis", options);

Assert.That(doc.GetText().Trim(), Is.EqualTo(findWholeWordsOnly ? "Louis will meet you in Jacksonville." : "Louis will meet you in Louisville."));
```

### See Also {#see-also}

* class [FindReplaceOptions](../)
* namespace [Aspose.Words.Replacing](../../../aspose.words.replacing/)
* assembly [Aspose.Words](../../../)
