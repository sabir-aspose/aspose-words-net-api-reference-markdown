---
title: "MissingMemberMessage"
second_title: "Aspose.Words for .NET"
description: "Discover the ReportingEngine MissingMemberMessage property, customize messages for missing object members with ease. Enhance user experience effortlessly!"
type: docs
url: "/net/aspose.words.reporting/reportingengine/missingmembermessage/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/reportingengine/missingmembermessage/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:16+00:00"
---
## ReportingEngine.MissingMemberMessage property {#reportingenginemissingmembermessage-property}

Gets or sets a string value printed instead of a template expression that represents a plain reference to a missing member of an object. The default value is an empty string.

```csharp
public string MissingMemberMessage { get; set; }
```

## Remarks {#remarks}

The property should be used in conjunction with the AllowMissingMembers option. Otherwise, an exception is thrown when a missing member of an object is encountered.

The property affects only printing of a template expression representing a plain reference to a missing object member. For example, printing of a binary operator, one of which operands references a missing object member, is not affected.

The value of this property cannot be set to null.

## Examples {#examples}

Shows how to allow missinng members.

```csharp
DocumentBuilder builder = new DocumentBuilder();
builder.Writeln("<<[missingObject.First().id]>>");
builder.Writeln("<<foreach [in missingObject]>><<[id]>><</foreach>>");

ReportingEngine engine = new ReportingEngine { Options = ReportBuildOptions.AllowMissingMembers };
engine.MissingMemberMessage = "Missed";
engine.BuildReport(builder.Document, new DataSet(), "");
```

### See Also {#see-also}

* class [ReportingEngine](../)
* namespace [Aspose.Words.Reporting](../../../aspose.words.reporting/)
* assembly [Aspose.Words](../../../)
