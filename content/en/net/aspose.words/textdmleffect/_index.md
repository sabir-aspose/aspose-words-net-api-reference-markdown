---
title: "TextDmlEffect"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.TextDmlEffect enum for enhancing text runs with dynamic DML effects. Elevate your document presentation effortlessly!"
type: docs
url: "/net/aspose.words/textdmleffect/"
source_url: "https://reference.aspose.com/words/net/aspose.words/textdmleffect/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:16:02+00:00"
---
## TextDmlEffect enumeration {#textdmleffect-enumeration}

Dml text effect for text runs.

```csharp
public enum TextDmlEffect
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Glow | `0` | Glow effect, in which a color blurred outline is added outside the edges of the object. |
| Fill | `1` | Fill overlay effect. |
| Shadow | `2` | Shadow effect. |
| Outline | `3` | Outline effect. |
| Effect3D | `4` | 3D effect. |
| Reflection | `5` | Reflection effect. |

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

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
