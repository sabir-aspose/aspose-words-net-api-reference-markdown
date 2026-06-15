---
title: "RecoveryMode"
second_title: "Aspose.Words for .NET"
description: "LoadOptions.RecoveryMode property sets how Aspose.Words handles document errors by recovery or strict loading."
type: docs
url: "/net/aspose.words.loading/loadoptions/recoverymode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/loadoptions/recoverymode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:41:09+00:00"
---
## LoadOptions.RecoveryMode property {#loadoptionsrecoverymode-property}

Defines how the document should be handled if errors occur during loading. Use this property to specify whether the system should attempt to recover the document or follow another defined behavior. The default value is TryRecover.

```csharp
public DocumentRecoveryMode RecoveryMode { get; set; }
```

## Examples {#examples}

Shows how to try to recover a document if errors occurred during loading.

```csharp
LoadOptions loadOptions = new LoadOptions();
loadOptions.RecoveryMode = DocumentRecoveryMode.TryRecover;

Document doc = new Document(MyDir + "Corrupted footnotes.docx", loadOptions);
```

### See Also {#see-also}

* enum [DocumentRecoveryMode](../../documentrecoverymode/)
* class [LoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
