---
title: "DisplayType"
second_title: "Aspose.Words for .NET"
description: "Discover the OfficeMath DisplayType property for flexible equation formatting\u2014choose between inline or standalone display for enhanced document clarity."
type: docs
url: "/net/aspose.words.math/officemath/displaytype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.math/officemath/displaytype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:46:31+00:00"
---
## OfficeMath.DisplayType property {#officemathdisplaytype-property}

Gets/sets Office Math display format type which represents whether an equation is displayed inline with the text or displayed on its own line.

```csharp
public OfficeMathDisplayType DisplayType { get; set; }
```

## Remarks {#remarks}

Display format type has effect for top level Office Math only.

Returned display format type is always Inline for nested Office Math.

## Examples {#examples}

Shows how to set office math display formatting.

```csharp
Document doc = new Document(MyDir + "Office math.docx");

OfficeMath officeMath = (OfficeMath)doc.GetChild(NodeType.OfficeMath, 0, true);

// OfficeMath nodes that are children of other OfficeMath nodes are always inline.
// The node we are working with is the base node to change its location and display type.
Assert.That(officeMath.MathObjectType, Is.EqualTo(MathObjectType.OMathPara));
Assert.That(officeMath.NodeType, Is.EqualTo(NodeType.OfficeMath));
Assert.That(officeMath.ParentParagraph, Is.EqualTo(officeMath.ParentNode));

// Change the location and display type of the OfficeMath node.
officeMath.DisplayType = OfficeMathDisplayType.Display;
officeMath.Justification = OfficeMathJustification.Left;

doc.Save(ArtifactsDir + "Shape.OfficeMath.docx");
```

### See Also {#see-also}

* enum [OfficeMathDisplayType](../../officemathdisplaytype/)
* class [OfficeMath](../)
* namespace [Aspose.Words.Math](../../../aspose.words.math/)
* assembly [Aspose.Words](../../../)
