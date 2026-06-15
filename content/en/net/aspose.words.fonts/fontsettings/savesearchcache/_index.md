---
title: "SaveSearchCache"
second_title: "Aspose.Words for .NET"
description: "Discover how the FontSettings SaveSearchCache method efficiently saves your font search cache to a stream, enhancing performance and user experience."
type: docs
url: "/net/aspose.words.fonts/fontsettings/savesearchcache/"
source_url: "https://reference.aspose.com/words/net/aspose.words.fonts/fontsettings/savesearchcache/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:38:07+00:00"
---
## FontSettings.SaveSearchCache method {#fontsettingssavesearchcache-method}

Saves the font search cache to the stream.

```csharp
public void SaveSearchCache(Stream outputStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| outputStream | Stream | Output stream. |

## Remarks {#remarks}

See [`SetFontsSources`](../setfontssources/) method description for more info.

## Examples {#examples}

Shows how to speed up the font cache initialization process.

```csharp
const string cacheKey1 = "Arvo";
const string cacheKey2 = "Arvo-Bold";
FontSettings parsedFonts = new FontSettings();
FontSettings loadedCache = new FontSettings();

parsedFonts.SetFontsSources(new FontSourceBase[]
{
    new FileFontSource(FontsDir + "Arvo-Regular.ttf", 0, cacheKey1),
    new FileFontSource(FontsDir + "Arvo-Bold.ttf", 0, cacheKey2)
});

using (MemoryStream cacheStream = new MemoryStream())
{
    parsedFonts.SaveSearchCache(cacheStream);
    loadedCache.SetFontsSources(new FontSourceBase[]
    {
        new SearchCacheStream(cacheKey1),
        new MemoryFontSource(File.ReadAllBytes(FontsDir + "Arvo-Bold.ttf"), 0, cacheKey2)
    }, cacheStream);
}

Assert.That(loadedCache.GetFontsSources().Length, Is.EqualTo(parsedFonts.GetFontsSources().Length));
```

Shows how to speed up the font cache initialization process (SearchCacheStream).

```csharp
/// <summary>
/// Load the font data only when required instead of storing it in the memory
/// for the entire lifetime of the "FontSettings" object.
/// </summary>
private class SearchCacheStream : StreamFontSource
{
    public SearchCacheStream(string cacheKey):base(0, cacheKey)
    {
    }

    public override Stream OpenFontDataStream()
    {
        return File.OpenRead(FontsDir + "Arvo-Regular.ttf");
    }
}
```

### See Also {#see-also}

* class [FontSettings](../)
* namespace [Aspose.Words.Fonts](../../../aspose.words.fonts/)
* assembly [Aspose.Words](../../../)
