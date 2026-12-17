# muselink-releases

MuseLink 自有版（local 系列）更新分发专用仓。

- 本仓只存放 release 产物：Windows 安装包、`latest.json` 更新清单与 Minisign 签名文件。
- 不含源码；源码在私有仓库维护。
- 应用内更新器从本仓 `releases/latest/download/latest.json` 拉取清单，并用固化在应用内的自有公钥验签；官方 MuseLink 的包无法通过验签、不会被装入。
