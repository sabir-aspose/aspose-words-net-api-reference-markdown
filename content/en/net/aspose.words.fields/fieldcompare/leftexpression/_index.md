---
title: "LeftExpression"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldCompare LeftExpression property, easily access or modify the left side of your comparison expressions for enhanced data analysis."
type: docs
url: "/net/aspose.words.fields/fieldcompare/leftexpression/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldcompare/leftexpression/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:29:09+00:00"
---
## FieldCompare.LeftExpression property {#fieldcompareleftexpression-property}

Gets or sets the left part of the comparison expression.

```csharp
public string LeftExpression { get; set; }
```

## Examples {#examples}

Shows how to compare expressions using a COMPARE field.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

FieldCompare field = (FieldCompare)builder.InsertField(FieldType.FieldCompare, true);
field.LeftExpression = "3";
field.ComparisonOperator = "<";
field.RightExpression = "2";
field.Update();

// The COMPARE field displays a "0" or a "1", depending on its statement's truth.
// The result of this statement is false so that this field will display a "0".
Assert.That(field.GetFieldCode(), Is.EqualTo(" COMPARE  3 < 2"));
Assert.That(field.Result, Is.EqualTo("0"));

builder.Writeln();

field = (FieldCompare)builder.InsertField(FieldType.FieldCompare, true);
field.LeftExpression = "5";
field.ComparisonOperator = "=";
field.RightExpression = "2 + 3";
field.Update();

// This field displays a "1" since the statement is true.
Assert.That(field.GetFieldCode(), Is.EqualTo(" COMPARE  5 = \"2 + 3\""));
Assert.That(field.Result, Is.EqualTo("1"));

doc.UpdateFields();
doc.Save(ArtifactsDir + "Field.COMPARE.docx");
```

### See Also {#see-also}

* class [FieldCompare](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
