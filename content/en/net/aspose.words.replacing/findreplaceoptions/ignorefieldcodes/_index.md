---
title: "IgnoreFieldCodes"
second_title: "Aspose.Words for .NET"
description: "Discover the FindReplaceOptions IgnoreFieldCodes property to easily manage text in field codes. Control visibility with a simple boolean setting!"
type: docs
url: "/net/aspose.words.replacing/findreplaceoptions/ignorefieldcodes/"
source_url: "https://reference.aspose.com/words/net/aspose.words.replacing/findreplaceoptions/ignorefieldcodes/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:35+00:00"
---
## FindReplaceOptions.IgnoreFieldCodes property {#findreplaceoptionsignorefieldcodes-property}

Gets or sets a boolean value indicating either to ignore text inside field codes. The default value is `false`.

```csharp
public bool IgnoreFieldCodes { get; set; }
```

## Remarks {#remarks}

This option affects only field codes (it does not ignore nodes between FieldSeparator and FieldEnd).

To ignore whole field, please use corresponding option [`IgnoreFields`](../ignorefields/).

## Examples {#examples}

Shows how to ignore text inside field codes.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.InsertField("INCLUDETEXT", "Test IT!");

FindReplaceOptions options = new FindReplaceOptions {IgnoreFieldCodes = ignoreFieldCodes};

// Replace 'T' in document ignoring text inside field code or not.
doc.Range.Replace(new Regex("T"), "*", options);
Console.WriteLine(doc.GetText());

Assert.That(doc.GetText().Trim(), Is.EqualTo(ignoreFieldCodes
        ? "\u0013INCLUDETEXT\u0014*est I*!\u0015"
        : "\u0013INCLUDE*EX*\u0014*est I*!\u0015"));
```

### See Also {#see-also}

* class [FindReplaceOptions](../)
* namespace [Aspose.Words.Replacing](../../../aspose.words.replacing/)
* assembly [Aspose.Words](../../../)
