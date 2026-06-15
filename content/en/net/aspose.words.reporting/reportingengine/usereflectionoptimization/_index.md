---
title: "UseReflectionOptimization"
second_title: "Aspose.Words for .NET"
description: "Optimize custom type member invocations with ReportingEngine's UseReflectionOptimization property. Enhance performance with dynamic class generation for better efficiency."
type: docs
url: "/net/aspose.words.reporting/reportingengine/usereflectionoptimization/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/reportingengine/usereflectionoptimization/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:20+00:00"
---
## ReportingEngine.UseReflectionOptimization property {#reportingengineusereflectionoptimization-property}

Gets or sets a value indicating whether invocations of custom type members performed via reflection API are optimized using dynamic class generation or not. The default value is `true`.

```csharp
public static bool UseReflectionOptimization { get; set; }
```

## Remarks {#remarks}

There are some scenarios where it is preferrable to disable this optimization. For example, if you are dealing with small collections of data items all the time, then an overhead of dynamic class generation can be more noticeable than an overhead of direct reflection API calls. The option does not have effect when run on iOS and reflection optimization is not used.

### See Also {#see-also}

* class [ReportingEngine](../)
* namespace [Aspose.Words.Reporting](../../../aspose.words.reporting/)
* assembly [Aspose.Words](../../../)
