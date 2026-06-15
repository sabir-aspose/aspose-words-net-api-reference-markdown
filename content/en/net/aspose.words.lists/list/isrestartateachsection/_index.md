---
title: "IsRestartAtEachSection"
second_title: "Aspose.Words for .NET"
description: "Discover the IsRestartAtEachSection property to control list numbering in sections. Enhance document organization with this easy-to-use feature!"
type: docs
url: "/net/aspose.words.lists/list/isrestartateachsection/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lists/list/isrestartateachsection/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:39:55+00:00"
---
## List.IsRestartAtEachSection property {#listisrestartateachsection-property}

Specifies whether list should be restarted at each section. Default value is `false`.

```csharp
public bool IsRestartAtEachSection { get; set; }
```

## Remarks {#remarks}

This option is supported only in RTF, DOC and DOCX document formats.

This option will be written to DOCX only if [`OoxmlCompliance`](../../../aspose.words.saving/ooxmlcompliance/) is higher then Ecma376_2006.

## Examples {#examples}

Shows how to configure a list to restart numbering at each section.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

doc.Lists.Add(ListTemplate.NumberDefault);

Aspose.Words.Lists.List docList = doc.Lists[0];
docList.IsRestartAtEachSection = restartListAtEachSection;

// The "IsRestartAtEachSection" property will only be applicable when
// the document's OOXML compliance level is to a standard that is newer than "OoxmlComplianceCore.Ecma376".
OoxmlSaveOptions options = new OoxmlSaveOptions
{
    Compliance = OoxmlCompliance.Iso29500_2008_Transitional
};

builder.ListFormat.List = docList;

builder.Writeln("List item 1");
builder.Writeln("List item 2");
builder.InsertBreak(BreakType.SectionBreakNewPage);
builder.Writeln("List item 3");
builder.Writeln("List item 4");

doc.Save(ArtifactsDir + "OoxmlSaveOptions.RestartingDocumentList.docx", options);

doc = new Document(ArtifactsDir + "OoxmlSaveOptions.RestartingDocumentList.docx");

Assert.That(doc.Lists[0].IsRestartAtEachSection, Is.EqualTo(restartListAtEachSection));
```

### See Also {#see-also}

* class [List](../)
* namespace [Aspose.Words.Lists](../../../aspose.words.lists/)
* assembly [Aspose.Words](../../../)
