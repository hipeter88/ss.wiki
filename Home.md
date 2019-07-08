安装Shadowsocks
输入下面的命令并回车，开始安装 Shadowsocks

bash <(curl -s -L https://git.io/ss.sh)
或者 bash <(curl -s -L https://raw.githubusercontent.com/hipeter88/ss/master/install.sh)
提示：你可以复制安装命令，然后在 Xshell 5 界面按一下 鼠标滚轮键或者按 Shift+Insert 即可粘贴，不能按 Ctrl+V 的。。。

如果提示 curl: command not found ，那是因为你的 VPS 没装 Curl
ubuntu/debian 系统安装 Curl 方法: apt-get update -y && apt-get install curl -y
centos 系统安装 Curl 方法: yum update -y && yum install curl -y
安装好 curl 之后就能安装脚本了

在你正确输入上面的安装命令之后，便会显示下图的界面
先选择安装，即是输入 1 ，然后你需要配置一下 Shadowsocks，端口，密码，协议

配置 Shadowsocks
备注：协议建议使用默认的，也就是 chacha20-ietf-poly1305，端口或者密码的话，随便你喜欢咯。
如果没有什么问题，按回车键继续
之后等待安装完成，一般来说，大概需要一分钟左右即可。

Shadowsocks安装完成
当出现下图所示证明 Shadowsocks 已经安装完成，你可以尝试使用客户端去连接一下是否可用了。

Shadowsocks 配置信息
Shadowsocks 管理面板
为了方便你管理 Shadowsocks，此脚本有一个管理面板，输入 ss 即可查看

Shadowsocks 管理面板
快速管理
ss menu 管理 Shadowsocks (同等于直接输入 ss)

ss info 查看 Shadowsocks 配置信息

ss config 更改 Shadowsocks 配置

ss qr 生成 Shadowsocks 配置二维码链接

ss status 查看 Shadowsocks 运行状态

ss start 启动 Shadowsocks

ss stop 停止 Shadowsocks

ss restart 重启 Shadowsocks

ss update 更新 Shadowsocks

ss update.sh 更新 Shadowsocks 管理脚本

ss uninstall 卸载 Shadowsocks

优化 Shadowsocks 速度
此脚本会自动开启 BBR 优化。如果你是使用 Debian9 系统，或者系统内核支持开启 BBR 优化的话。
当然，你可以使用 BBR 魔改版本或者 锐速 等方式去优化。

卸载 Shadowsocks
如果你需要卸载 Shadowsocks。
使用命令：ss uninstall，然后输入 y 即可。

更新 Shadowsocks
如果你需要更新 Shadowsocks 服务器端，使用命令：ss update，脚本便会更新 Shadowsocks 版本。

结束
一键安装脚本说明： Shadowsocks-Go 一键安装脚本 & 管理脚本

分享
如果这篇文章对你帮助的话，记得分享给你的小伙伴们哦。

提示
由于使用了 chacha20-ietf-poly1305 加密算法，如果你的客户端没有这个加密算法选择的话，那么你就应该更新 Shadowsocks 客户端啦。
Shadowsocks 客户端下载：https://shadowsocks.org/en/download/clients.html
加密算法相关：https://shadowsocks.org/en/spec/AEAD-Ciphers.html
