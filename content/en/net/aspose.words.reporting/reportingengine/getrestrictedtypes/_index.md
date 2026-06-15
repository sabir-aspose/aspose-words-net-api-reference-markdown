---
title: "GetRestrictedTypes"
second_title: "Aspose.Words for .NET"
description: "Discover the ReportingEngine GetRestrictedTypes method, which identifies inaccessible member types and derived types for enhanced template syntax control."
type: docs
url: "/net/aspose.words.reporting/reportingengine/getrestrictedtypes/"
source_url: "https://reference.aspose.com/words/net/aspose.words.reporting/reportingengine/getrestrictedtypes/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:15+00:00"
---
## ReportingEngine.GetRestrictedTypes method {#reportingenginegetrestrictedtypes-method}

Returns types, which members as well as which derived types’ members should be inaccessible by the engine through template syntax.

```csharp
public static Type[] GetRestrictedTypes()
```

### Return Value {#return-value}

Types, which members as well as which derived types’ members should be inaccessible by the engine through template syntax.

## Remarks {#remarks}

The returned array contains items previously set using [`SetRestrictedTypes`](../setrestrictedtypes/).

Changing items of the returned array has no effect on restricted types. To change restricted types, use [`SetRestrictedTypes`](../setrestrictedtypes/) instead.

### See Also {#see-also}

* class [ReportingEngine](../)
* namespace [Aspose.Words.Reporting](../../../aspose.words.reporting/)
* assembly [Aspose.Words](../../../)
