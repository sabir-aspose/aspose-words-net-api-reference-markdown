---
title: "IncludeCountryOrRegionName"
second_title: "Aspose.Words for .NET"
description: "Discover the FieldAddressBlock IncludeCountryOrRegionName property to easily manage country/region name inclusion for enhanced address formatting."
type: docs
url: "/net/aspose.words.fields/fieldaddressblock/includecountryorregionname/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fields/fieldaddressblock/includecountryorregionname/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:27:19+00:00"
---
## FieldAddressBlock.IncludeCountryOrRegionName property {#fieldaddressblockincludecountryorregionname-property}

Gets or sets whether to include the name of the country/region.

```csharp
public string IncludeCountryOrRegionName { get; set; }
```

## Examples {#examples}

Shows how to insert an ADDRESSBLOCK field.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

FieldAddressBlock field = (FieldAddressBlock)builder.InsertField(FieldType.FieldAddressBlock, true);

Assert.That(field.GetFieldCode(), Is.EqualTo(" ADDRESSBLOCK "));

// Setting this to "2" will include all countries and regions,
// unless it is the one specified in the ExcludedCountryOrRegionName property.
field.IncludeCountryOrRegionName = "2";
field.FormatAddressOnCountryOrRegion = true;
field.ExcludedCountryOrRegionName = "United States";
field.NameAndAddressFormat = "<Title> <Forename> <Surname> <Address Line 1> <Region> <Postcode> <Country>";

// By default, this property will contain the language ID of the first character of the document.
// We can set a different culture for the field to format the result with like this.
field.LanguageId = new CultureInfo("en-US").LCID.ToString();

Assert.That(field.GetFieldCode(), Is.EqualTo(" ADDRESSBLOCK  \\c 2 \\d \\e \"United States\" \\f \"<Title> <Forename> <Surname> <Address Line 1> <Region> <Postcode> <Country>\" \\l 1033"));
```

### See Also {#see-also}

* class [FieldAddressBlock](../)
* namespace [Aspose.Words.Fields](../../../aspose.words.fields/)
* assembly [Aspose.Words](../../../)
