---
title: "Locked"
second_title: "Aspose.Words for .NET"
description: "Discover the Style Locked property, control style locking for enhanced design flexibility and consistency in your projects. Unlock your creativity today!"
type: docs
url: "/net/aspose.words/style/locked/"
source_url: "https://reference.aspose.com/words/net/aspose.words/style/locked/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:58+00:00"
---
## Style.Locked property {#stylelocked-property}

Specifies whether this style is locked.

```csharp
public bool Locked { get; set; }
```

## Examples {#examples}

Shows how to lock style.

```csharp
Document doc = new Document();

Style styleHeading1 = doc.Styles[StyleIdentifier.Heading1];
if (!styleHeading1.Locked)
    styleHeading1.Locked = true;

doc.Save(ArtifactsDir + "Styles.LockStyle.docx");
```

### See Also {#see-also}

* class [Style](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
