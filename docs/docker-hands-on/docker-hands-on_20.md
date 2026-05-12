# 检查 Python 容器

通过检查容器，您可以查看容器的完整网络及其他配置信息。执行以下命令检查 Python 容器。

`sudo docker inspect tender_kowalevski`

此命令将以 JSON 格式返回容器的所有信息。示例输出如下所示。

![image](img/00073.jpeg)

如需更精细的输出，您可以请求容器的特定信息。例如：

`sudo docker inspect -f '{{ .NetworkSettings.IPAddress }}' tender_kowalevski`

上述命令将输出容器的 IP 地址。

![image](img/00074.jpeg)

