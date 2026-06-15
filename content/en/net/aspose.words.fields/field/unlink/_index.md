---
title: "Unlink"
second_title: "Aspose.Words for .NET"
description: "Discover the Field Unlink method to effortlessly unlink fields, enhancing your data management and streamlining your workflow for optimal results."
type: docs
url: "/net/aspose.words.fields/field/unlink/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/field/unlink/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:27:10+00:00"
---
## Field.Unlink method {#fieldunlink-method}

Performs the field unlink.

```csharp
public bool Unlink()
```

### Return Value {#return-value}

`true` if the field has been unlinked, otherwise `false`.

## Remarks {#remarks}

Replaces the field with its most recent result.

Some fields, such as XE (Index Entry) fields and SEQ (Sequence) fields, cannot be unlinked.

## Examples {#examples}

Shows how to unlink a field.

```csharp
Document doc = new Document(MyDir + "Linked fields.docx");
doc.Range.Fields[1].Unlink();
```

### See Also {#see-also}

* class [Field](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
