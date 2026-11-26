# Apple证书屏蔽验证（Surge 版）

屏蔽 Apple 证书验证域名，让过期证书能够暂时继续使用。

改自 [salem-2007/apple-cert-block](https://github.com/salem-2007/apple-cert-block)（Apache-2.0），转为 Surge 模块格式，并把 `ppq.apple.com` 改为直连。

## 安装

Surge → 模块 → 安装新模块，粘贴：

https://raw.githubusercontent.com/XunYe666/AntiRevoke-Surge/main/AntiRevoke.sgmodule

## 说明

- 除 `ppq.apple.com`（DIRECT）外，其余验证域名（OCSP / CRL 等）均为 REJECT。
- 模块里的 MITM 部分需要安装证书才生效，不装也不影响屏蔽。
