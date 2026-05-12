# DELETE

`DELETE`方法是向服务器发出请求，要求删除请求 URI 所寻址的资源。规范警告说，服务器可能会覆盖`DELETE`而不删除资源。通常，`DELETE`被实现为停用而非移除资源。客户端无法保证真正删除已经发生，即使来自服务器的返回消息指示成功完成。

___________

²² [`tools.ietf.org/html/rfc5789`](http://tools.ietf.org/html/rfc5789)

![images](img/9781430241102_Fig10-02a.jpg)

**图 10-2a.** 正确执行的完整`PUT`是幂等的。

![images](img/9781430241102_Fig10-02b.jpg)

**图 10-2b.** 使用`PUT`不当实现的局部更新可能是不幂等的。

