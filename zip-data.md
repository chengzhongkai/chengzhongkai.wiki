# Python
```py
>>> import zlib

>>> s = '{"foo": "bar"}'
>>> compress = zlib.compress(s)
>>> print compress.encode('base64')

>>> "eJyrVkrLz1eyUlBKSixSqgUAIJgEVA=="
```

# [zlib.js](https://github.com/imaya/zlib.js)
```js
var s = atob("eJyrVkrLz1eyUlBKSixSqgUAIJgEVA==");

var data = new Array(s.length);
for (i = 0, il = s.length; i < il; ++i) {
    data[i] = s.charCodeAt(i);
}

var inflate = new Zlib.Inflate(data);
var decompress = inflate.decompress();
var plain = new TextDecoder("utf-8").decode(decompress);

plain 
'{"foo": "bar"}'
```

# [jszip](https://github.com/Stuk/jszip)
