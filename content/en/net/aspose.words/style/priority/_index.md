---
title: "Priority"
second_title: "Aspose.Words for .NET"
description: "Discover how to manage Style Priority settings to optimize style sorting in your task pane. Enhance your workflow with efficient style organization!"
type: docs
url: "/net/aspose.words/style/priority/"
source_url: "https://reference.aspose.com/words/net/aspose.words/style/priority/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:01+00:00"
---
## Style.Priority property {#stylepriority-property}

Gets/sets the integer value that represents the priority for sorting the styles in the Styles task pane.

```csharp
public int Priority { get; set; }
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
