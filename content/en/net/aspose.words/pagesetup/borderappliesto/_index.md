---
title: "BorderAppliesTo"
second_title: "Aspose.Words for .NET"
description: "Discover how the PageSetup BorderAppliesTo property enhances your document layout by controlling page border printing for a polished, professional look."
type: docs
url: "/net/aspose.words/pagesetup/borderappliesto/"
source_url: "https://reference.aspose.com/words/net/aspose.words/pagesetup/borderappliesto/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:19+00:00"
---
## PageSetup.BorderAppliesTo property {#pagesetupborderappliesto-property}

Specifies which pages the page border is printed on.

```csharp
public PageBorderAppliesTo BorderAppliesTo { get; set; }
```

## Examples {#examples}

Shows how to create a wide blue band border at the top of the first page.

```csharp
Document doc = new Document();

PageSetup pageSetup = doc.Sections[0].PageSetup;
pageSetup.BorderAlwaysInFront = false;
pageSetup.BorderDistanceFrom = PageBorderDistanceFrom.PageEdge;
pageSetup.BorderAppliesTo = PageBorderAppliesTo.FirstPage;

Border border = pageSetup.Borders[BorderType.Top];
border.LineStyle = LineStyle.Single;
border.LineWidth = 30;
border.Color = Color.Blue;
border.DistanceFromText = 0;

doc.Save(ArtifactsDir + "PageSetup.PageBorderProperties.docx");
```

### See Also {#see-also}

* enum [PageBorderAppliesTo](../../pageborderappliesto/)
* class [PageSetup](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
