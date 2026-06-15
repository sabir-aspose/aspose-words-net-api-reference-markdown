---
title: "DisplayResult"
second_title: "Aspose.Words for .NET"
description: "Discover the Field DisplayResult property that delivers the text for your displayed field results, enhancing clarity and user experience."
type: docs
url: "/net/aspose.words.fields/field/displayresult/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/field/displayresult/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:26:54+00:00"
---
## Field.DisplayResult property {#fielddisplayresult-property}

Gets the text that represents the displayed field result.

```csharp
public string DisplayResult { get; }
```

## Remarks {#remarks}

The [`UpdateListLabels`](../../../aspose.words/document/updatelistlabels/) method must be called to obtain correct value for the [`FieldListNum`](../../fieldlistnum/), [`FieldAutoNum`](../../fieldautonum/), [`FieldAutoNumOut`](../../fieldautonumout/) and [`FieldAutoNumLgl`](../../fieldautonumlgl/) fields.

## Examples {#examples}

Shows how to get the real text that a field displays in the document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("This document was written by ");
FieldAuthor fieldAuthor = (FieldAuthor)builder.InsertField(FieldType.FieldAuthor, true);
fieldAuthor.AuthorName = "John Doe";

// We can use the DisplayResult property to verify what exact text
// a field would display in its place in the document.
Assert.That(fieldAuthor.DisplayResult, Is.EqualTo(string.Empty));

// Fields do not maintain accurate result values in real-time. 
// To make sure our fields display accurate results at any given time,
// such as right before a save operation, we need to update them manually.
fieldAuthor.Update();

Assert.That(fieldAuthor.DisplayResult, Is.EqualTo("John Doe"));

doc.Save(ArtifactsDir + "Field.DisplayResult.docx");
```

### See Also {#see-also}

* class [Field](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
