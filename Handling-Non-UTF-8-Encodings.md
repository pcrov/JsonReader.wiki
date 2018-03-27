[RFC 8259][1] specifies that:
> JSON text exchanged between systems that are not part of a closed ecosystem MUST be encoded using UTF-8.

While this allows for other encodings to be used within a closed ecosystem, this parser only supports UTF-8 and there are no plans to change that.

If you need to parse JSON that's in another encoding you can use an [iconv][2] stream filter to transcode it to UTF-8 on the fly.

Either set it on an existing stream via [`stream_filter_append()`][3] that's then passed to [`stream()`][4]:
```php
use pcrov\JsonReader\JsonReader;

$stream = fopen("UTF-32.json", "rb");
stream_filter_append($stream, "convert.iconv.UTF-32/UTF-8");

$reader = new JsonReader();
$reader->stream($stream);

while($reader->read()) { /* do stuff */ }

$reader->close();
fclose($stream);
```

Or as part of the URI passed to [`open()`][5]:
```php
$reader->open(
    "php://filter/read=" .
    urlencode("convert.iconv.UTF-32/UTF-8") .
    "/resource=UTF-32.json"
);
```

Keep in mind that any output from the reader will be in UTF-8.

[1]: https://tools.ietf.org/html/rfc8259#section-8.1
[2]: http://php.net/iconv
[3]: http://php.net/stream_filter_append
[4]: https://github.com/pcrov/JsonReader/wiki/JsonReader-API#streamresource-stream--void
[5]: https://github.com/pcrov/JsonReader/wiki/JsonReader-API#openstring-uri--void