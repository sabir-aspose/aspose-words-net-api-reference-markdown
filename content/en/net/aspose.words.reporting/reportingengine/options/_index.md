---
title: "Options"
second_title: "Aspose.Words for .NET"
description: "Discover the ReportingEngine Options property to easily customize report-building behaviors with flexible flags for optimal performance and control."
type: docs
url: "/net/aspose.words.reporting/reportingengine/options/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/reportingengine/options/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:17+00:00"
---
## ReportingEngine.Options property {#reportingengineoptions-property}

Gets or sets a set of flags controlling behavior of this [`ReportingEngine`](../) instance while building a report.

```csharp
public ReportBuildOptions Options { get; set; }
```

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

* enum [ReportBuildOptions](../../reportbuildoptions/)
* class [ReportingEngine](../)
* namespace [Aspose.Words.Reporting](../../../aspose.words.reporting/)
* assembly [Aspose.Words](../../../)
