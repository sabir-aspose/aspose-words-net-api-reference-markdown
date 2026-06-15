---
title: "GetFieldNames"
second_title: "Aspose.Words for .NET"
description: "Discover the GetFieldNames method in FieldAddressBlock. Effortlessly retrieve mail merge field names to enhance your document automation process."
type: docs
url: "/net/aspose.words.fields/fieldaddressblock/getfieldnames/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldaddressblock/getfieldnames/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:27:18+00:00"
---
## FieldAddressBlock.GetFieldNames method {#fieldaddressblockgetfieldnames-method}

Returns a collection of mail merge field names used by the field.

```csharp
public string[] GetFieldNames()
```

## Examples {#examples}

Shows how to get mail merge field names used by a field.

```csharp
Document doc = new Document(MyDir + "Field sample - ADDRESSBLOCK.docx");

string[] addressFieldsExpect =
{
    "Company", "First Name", "Middle Name", "Last Name", "Suffix", "Address 1", "City", "State",
    "Country or Region", "Postal Code"
};

FieldAddressBlock addressBlockField = (FieldAddressBlock) doc.Range.Fields[0];
string[] addressBlockFieldNames = addressBlockField.GetFieldNames();
```

### See Also {#see-also}

* class [FieldAddressBlock](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
