---
title: "RemoveField"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove entire form fields with the FormField RemoveField method, enhancing your document's clarity and organization."
type: docs
url: "/net/aspose.words.fields/formfield/removefield/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/formfield/removefield/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:36:35+00:00"
---
## FormField.RemoveField method {#formfieldremovefield-method}

Removes the complete form field, not just the form field special character.

```csharp
public void RemoveField()
```

## Remarks {#remarks}

If there is a bookmark associated with the form field, the bookmark is not removed.

## Examples {#examples}

Shows how to delete a form field.

```csharp
Document doc = new Document(MyDir + "Form fields.docx");

FormField formField = doc.Range.FormFields[3];
formField.RemoveField();
```

### See Also {#see-also}

* class [FormField](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
