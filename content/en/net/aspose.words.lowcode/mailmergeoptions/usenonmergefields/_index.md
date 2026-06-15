---
title: "UseNonMergeFields"
second_title: "Aspose.Words for .NET"
description: "Unlock advanced mail merge capabilities with the UseNonMergeFields property. Seamlessly integrate MERGEFIELD and other field types for enhanced document customization."
type: docs
url: "/net/aspose.words.lowcode/mailmergeoptions/usenonmergefields/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lowcode/mailmergeoptions/usenonmergefields/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:59+00:00"
---
## MailMergeOptions.UseNonMergeFields property {#mailmergeoptionsusenonmergefields-property}

When `true`, specifies that in addition to MERGEFIELD fields, mail merge is performed into some other types of fields and also into “{{fieldName}}” tags.

```csharp
public bool UseNonMergeFields { get; set; }
```

## Remarks {#remarks}

Normally, mail merge is only performed into MERGEFIELD fields, but several customers had their reporting built using other fields and had many documents created this way. To simplify migration (and because this approach was independently used by several customers) the ability to mail merge into other fields was introduced.

When `UseNonMergeFields` is set to `true`, Aspose.Words will perform mail merge into the following fields:

MERGEFIELD FieldName

MACROBUTTON NOMACRO FieldName

IF 0 = 0 “{FieldName}” ""

Also, when `UseNonMergeFields` is set to `true`, Aspose.Words will perform mail merge into text tags “{{fieldName}}”. These are not fields, but just text tags.

### See Also {#see-also}

* class [MailMergeOptions](../)
* namespace [Aspose.Words.LowCode](../../../aspose.words.lowcode/)
* assembly [Aspose.Words](../../../)
