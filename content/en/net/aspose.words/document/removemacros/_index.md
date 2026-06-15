---
title: "RemoveMacros"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove all macros, toolbars, and custom command settings from your VBA project with the Document RemoveMacros method for a cleaner document."
type: docs
url: "/net/aspose.words/document/removemacros/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/removemacros/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:53+00:00"
---
## Document.RemoveMacros method {#documentremovemacros-method}

Removes all macros (the VBA project) as well as toolbars and command customizations from the document.

```csharp
public void RemoveMacros()
```

## Remarks {#remarks}

By removing all macros from a document you can ensure the document contains no macro viruses.

## Examples {#examples}

Shows how to remove all macros from a document.

```csharp
Document doc = new Document(MyDir + "Macro.docm");

Assert.That(doc.HasMacros, Is.True);
Assert.That(doc.VbaProject.Name, Is.EqualTo("Project"));

// Remove the document's VBA project, along with all its macros.
doc.RemoveMacros();

Assert.That(doc.HasMacros, Is.False);
Assert.That(doc.VbaProject, Is.Null);
```

### See Also {#see-also}

* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
