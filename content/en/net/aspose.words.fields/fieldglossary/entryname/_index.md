---
title: "EntryName"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldGlossary EntryName property to easily manage glossary entries\u2014get or set names for seamless content integration."
type: docs
url: "/net/aspose.words.fields/fieldglossary/entryname/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldglossary/entryname/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:31:03+00:00"
---
## FieldGlossary.EntryName property {#fieldglossaryentryname-property}

Gets or sets the name of the glossary entry to insert.

```csharp
public string EntryName { get; set; }
```

## Examples {#examples}

Shows how to display a building block with AUTOTEXT and GLOSSARY fields.

```csharp
Document doc = new Document();

// Create a glossary document and add an AutoText building block to it.
doc.GlossaryDocument = new GlossaryDocument();
BuildingBlock buildingBlock = new BuildingBlock(doc.GlossaryDocument);
buildingBlock.Name = "MyBlock";
buildingBlock.Gallery = BuildingBlockGallery.AutoText;
buildingBlock.Category = "General";
buildingBlock.Description = "MyBlock description";
buildingBlock.Behavior = BuildingBlockBehavior.Paragraph;
doc.GlossaryDocument.AppendChild(buildingBlock);

// Create a source and add it as text to our building block.
Document buildingBlockSource = new Document();
DocumentBuilder buildingBlockSourceBuilder = new DocumentBuilder(buildingBlockSource);
buildingBlockSourceBuilder.Writeln("Hello World!");

Node buildingBlockContent = doc.GlossaryDocument.ImportNode(buildingBlockSource.FirstSection, true);
buildingBlock.AppendChild(buildingBlockContent);

// Set a file which contains parts that our document, or its attached template may not contain.
doc.FieldOptions.BuiltInTemplatesPaths = new[] { MyDir + "Busniess brochure.dotx" };

DocumentBuilder builder = new DocumentBuilder(doc);

// Below are two ways to use fields to display the contents of our building block.
// 1 -  Using an AUTOTEXT field:
FieldAutoText fieldAutoText = (FieldAutoText)builder.InsertField(FieldType.FieldAutoText, true);
fieldAutoText.EntryName = "MyBlock";

Assert.That(fieldAutoText.GetFieldCode(), Is.EqualTo(" AUTOTEXT  MyBlock"));

// 2 -  Using a GLOSSARY field:
FieldGlossary fieldGlossary = (FieldGlossary)builder.InsertField(FieldType.FieldGlossary, true);
fieldGlossary.EntryName = "MyBlock";

Assert.That(fieldGlossary.GetFieldCode(), Is.EqualTo(" GLOSSARY  MyBlock"));

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.AUTOTEXT.GLOSSARY.dotx");
```

### See Also {#see-also}

* class [FieldGlossary](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
