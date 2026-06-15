---
title: "ContinuousSectionRestart"
second_title: "Aspose.Words for .NET"
description: "Explore the Aspose.Words.Layout.ContinuousSectionRestart enum for flexible page numbering options in continuous sections. Enhance document layout effortlessly!"
type: docs
url: "/net/aspose.words.layout/continuoussectionrestart/"
source_url: "https://reference.aspose.com/words/net/aspose.words.layout/continuoussectionrestart/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:52+00:00"
---
## ContinuousSectionRestart enumeration {#continuoussectionrestart-enumeration}

Represents different behaviors when computing page numbers in a continuous section that restarts page numbering.

```csharp
public enum ContinuousSectionRestart
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Always | `0` | Page numbering always restarts regardless of content flow. |
| FromNewPageOnly | `1` | Page numbering restarts only if there is no other content before the section on the page where the section starts. |

## Examples {#examples}

Shows how to control page numbering in a continuous section.

```csharp
Document doc = new Document(MyDir + "Continuous section page numbering.docx");

// By default Aspose.Words behavior matches the Microsoft Word 2019.
// If you need old Aspose.Words behavior, repetitive Microsoft Word 2016, use 'ContinuousSectionRestart.FromNewPageOnly'.
// Page numbering restarts only if there is no other content before the section on the page where the section starts,
// because of that the numbering will reset to 2 from the second page.
doc.LayoutOptions.ContinuousSectionPageNumberingRestart = ContinuousSectionRestart.FromNewPageOnly;
doc.UpdatePageLayout();

doc.Save(ArtifactsDir + "Layout.RestartPageNumberingInContinuousSection.pdf");
```

### See Also {#see-also}

* namespace [Aspose.Words.Layout](../../aspose.words.layout/)
* assembly [Aspose.Words](../../)
