---
title: "HasDmlEffect"
second_title: "Aspose.Words for .NET"
description: "Discover if a specific DrawingML text effect is applied with the Font HasDmlEffect method. Enhance your document's visual appeal effortlessly!"
type: docs
url: "/net/aspose.words/font/hasdmleffect/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/hasdmleffect/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:04+00:00"
---
## Font.HasDmlEffect method {#fonthasdmleffect-method}

Checks if particular DrawingML text effect is applied.

```csharp
public bool HasDmlEffect(TextDmlEffect dmlEffectType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dmlEffectType | TextDmlEffect | DrawingML text effect type. |

### Return Value {#return-value}

`true` if particular DrawingML text effect is applied.

## Examples {#examples}

Shows how to check if a run displays a DrawingML text effect.

```csharp
Document doc = new Document(MyDir + "DrawingML text effects.docx");

RunCollection runs = doc.FirstSection.Body.FirstParagraph.Runs;

Assert.That(runs[0].Font.HasDmlEffect(TextDmlEffect.Shadow), Is.True);
Assert.That(runs[1].Font.HasDmlEffect(TextDmlEffect.Shadow), Is.True);
Assert.That(runs[2].Font.HasDmlEffect(TextDmlEffect.Reflection), Is.True);
Assert.That(runs[3].Font.HasDmlEffect(TextDmlEffect.Effect3D), Is.True);
Assert.That(runs[4].Font.HasDmlEffect(TextDmlEffect.Fill), Is.True);
```

### See Also {#see-also}

* enum [TextDmlEffect](../../textdmleffect/)
* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
