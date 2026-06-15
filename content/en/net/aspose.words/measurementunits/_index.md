---
title: "MeasurementUnits"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.MeasurementUnits enum for precise unit selection in document processing. Enhance your workflow with accurate measurement options!"
type: docs
url: "/net/aspose.words/measurementunits/"
source_url: "https://reference.aspose.com/words/net/aspose.words/measurementunits/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:10:25+00:00"
---
## MeasurementUnits enumeration {#measurementunits-enumeration}

Specifies the unit of measurement.

```csharp
public enum MeasurementUnits
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Inches | `0` | Inches. |
| Centimeters | `1` | Centimeters. |
| Millimeters | `2` | Millimeters. |
| Points | `3` | Points. |
| Picas | `4` | Picas (commonly used in traditional typewriter font spacing). |

## Examples {#examples}

Shows how to make a saved document conform to an older ODT schema.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

OdtSaveOptions saveOptions = new OdtSaveOptions
{
    MeasureUnit = OdtSaveMeasureUnit.Centimeters,
    IsStrictSchema11 = exportToOdt11Specs
};

doc.Save(ArtifactsDir + "OdtSaveOptions.Odt11Schema.odt", saveOptions);

doc = new Document(ArtifactsDir + "OdtSaveOptions.Odt11Schema.odt");
Assert.That(doc.LayoutOptions.RevisionOptions.MeasurementUnit, Is.EqualTo(Aspose.Words.MeasurementUnits.Centimeters));
```

### See Also {#see-also}

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
