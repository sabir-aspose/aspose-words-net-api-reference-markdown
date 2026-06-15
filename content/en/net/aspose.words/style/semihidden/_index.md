---
title: "SemiHidden"
second_title: "Aspose.Words for .NET"
description: "Discover how the SemiHidden property controls style visibility in the Styles gallery and task pane, enhancing your design workflow and efficiency."
type: docs
url: "/net/aspose.words/style/semihidden/"
source_url: "https://reference.aspose.com/words/net/aspose.words/style/semihidden/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:03+00:00"
---
## Style.SemiHidden property {#stylesemihidden-property}

Gets/sets whether the style hides from the Styles gallery and from the Styles task pane.

```csharp
public bool SemiHidden { get; set; }
```

## Examples {#examples}

Shows how to prioritize and hide a style.

```csharp
Document doc = new Document();
Style styleTitle = doc.Styles[StyleIdentifier.Subtitle];

if (styleTitle.Priority == 9)
    styleTitle.Priority = 10;

if (!styleTitle.UnhideWhenUsed)
    styleTitle.UnhideWhenUsed = true;

if (styleTitle.SemiHidden)
    styleTitle.SemiHidden = true;

doc.Save(ArtifactsDir + "Styles.StylePriority.docx");
```

### See Also {#see-also}

* class [Style](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
