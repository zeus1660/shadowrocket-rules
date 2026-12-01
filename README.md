# Shadowrocket AgentRoute

个人小火箭配置，提供固定下载地址和扫码导入。配置不包含代理节点、订阅链接或节点密码。

## URL 导入

复制下面的完整地址，在 Shadowrocket → 配置 → 右上角「+」中粘贴并下载，然后选择使用这份配置：

```text
https://raw.githubusercontent.com/zeus1660/shadowrocket-rules/main/Shadowrocket-AgentRoute.conf
```

[查看 / 下载配置](https://raw.githubusercontent.com/zeus1660/shadowrocket-rules/main/Shadowrocket-AgentRoute.conf)

## 扫码导入

打开 Shadowrocket 的扫一扫，扫描下面的二维码，按应用提示添加配置：

![Shadowrocket 配置导入二维码](Shadowrocket-AgentRoute-QR.png)

二维码编码的是配置导入指令：

```text
shadowrocket://config/add/https://raw.githubusercontent.com/zeus1660/shadowrocket-rules/main/Shadowrocket-AgentRoute.conf
```

如果扫码入口没有识别，请使用上面的 URL 导入方式。

## 使用说明

- 此文件原样发布自 `Shadowrocket-AgentRoute.conf`，没有修改分流或 DNS 设置。
- 先在 Shadowrocket 中准备并选中自己的节点；配置中的 `PROXY` 使用当前选中的节点。链式代理需要预先在应用中设置好。
- 全局路由选择「配置」，选用本配置后断开并重新连接。
- 当前配置以 `FINAL,PROXY` 为默认出口，保留局域网直连以及上游 REJECT 规则。
- 配置引用 `ryuu-restart/agent-route` 的远程规则集，导入后的实际解析、规则加载和连通性需要在 iPhone 上验证。

## 更新

以后修改本仓库 `main` 分支的同名 `.conf` 文件即可保持 URL 和二维码不变。在小火箭中重新通过此 URL 下载 / 更新配置。

桌面文件不会自动同步到 GitHub，本仓库未设置定时更新。

本仓库公开可见，请勿提交节点密码、订阅令牌、私钥或其他秘密。

分发方式参考 [Johnshall/Shadowrocket-ADBlock-Rules-Forever](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever#规则使用方法)。
