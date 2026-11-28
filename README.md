# 柜台认领中的身份歧义和按用途验证

`lab/` 提供本地资料接口，`data/` 保存各来源的合成记录。运行使用 Linux 和 Node.js 22。资料不含真实客户账户或联系方式。服务器只监听回环地址，默认端口为 4190，可通过 `PORT` 修改。设置 `LAB_PORT` 时优先使用它。`GET /health` 检查资料服务是否已就绪。

```sh
npm ci --ignore-scripts --no-audit --no-fund
npm test
npm start
```

`npm test` 核对资料接口、合成签名以及适用的身份提供方交互。`GET /sources` 查询可用资料源。`GET /sources/{id}/key` 返回该次服务实例的公开 JWK，`GET /sources/{id}/records` 返回全部登记记录，附加记录编号可查询单条。编号的作用范围是资料源。响应是以数组封装的签认数据，`payload` 是含 `issuer` 的原始 JSON 的 Base64URL 编码，`signature` 是对 `payload` 的 ASCII 字节作的 Ed25519 签名。资料服务不接受写入。给出的时刻使用 UTC，时刻字段按各自来源解释。资料服务重启会更新演练密钥。

## 资料来源

- `directory`。初始顾客与联络群。`contactRef` 是合成联系地址，出现在两个账号并不等价于同一身份。`accounts` 是顾客登记的索引编号。
- `north`。北店取件凭条及订正，`person` 是买方柜台登记身份。`use` 指北店的资料类别，凭条编号在门店内生效。
- `south`。南店凭条及资料。编号、来源和用途一起辨认。
- `buyer-group`。采购团对单件资料的代理指定。`principal` 是客户，`delegate` 是办理人，`source` 是允许代办的门店。
- `verification`。联络服务登记的控制权观察。`challengeId` 标识发起请求的挑战，`contactRef` 表示响应实际收到的地址。
- `session-observations`。原售后服务的身份核验记录。`evidence` 的第一项是来源，第二项是来源编号。`basis` 区分本人核验过的资料和指定代办范围。
