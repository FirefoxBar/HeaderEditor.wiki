# English

### Why is "header name" reduced to lowercase?

[RFC 2616](https://tools.ietf.org/html/rfc2616.html#section-4.2) says:

> Each header field consists of a name followed by a colon (":") and the field value. Field names are case-insensitive.

So, since 4.0.0, Header Editor will reduce "header name" to lowercase. Except for custom functions: the custom function will still get the original header (except that it has been modified by other rules)

### Can I delete a header in a simple way?

Yes, just modify it to `_header_editor_remove_`

### Other questions?

Just [submit a issue](https://github.com/FirefoxBar/HeaderEditor/issues/new/choose)

# 简体中文 

### 为什么“头名称”变成小写了？

[RFC 2616](https://tools.ietf.org/html/rfc2616.html#section-4.2)中写到:

> Each header field consists of a name followed by a colon (":") and the field value. Field names are case-insensitive.

因此，从4.0.0开始，Header Editor会将“头名称”变为小写。但自定义函数除外：除了已被其他规则修改的头外，自定义函数获取到的仍然是原始头

### 我能以简单的方式删除头吗?

可以，只需将其修改为`_header_editor_remove_`

### 还有问题？

请[提交issue](https://github.com/FirefoxBar/HeaderEditor/issues/new/choose)