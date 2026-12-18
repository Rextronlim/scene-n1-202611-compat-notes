# 官方版本核对

核对日期：2026-12-19（Asia/Shanghai）

## 1. 官网与下载入口

官网入口：

- `https://vtools.omarea.com/` → `https://omarea.com/`
- 浏览器实际渲染首页后，主下载按钮显示为 **立即下载 N1 2026.11**。

官网下载页会根据 Android 版本选择版本清单；Android 10 及以上对应 N1 清单。

## 2. 官方版本接口

接口：

```text
https://vtools.oss-cn-beijing.aliyuncs.com/vi/SceneN1.json
```

核对时返回的关键字段：

```json
{
  "title": "Scene N1 2026.11",
  "versionName": "N1 2026.11",
  "versionCode": "920261204",
  "message": "全量推送的正式版，具体版本差异请查看 https://download.omarea.com/sceneN1/SceneN1.logs.txt"
}
```

该接口同时给出了蓝奏云下载入口。为避免把第三方网盘的动态链接固化进文档，这里只记录官网入口、版本接口与官方更新日志地址。

## 3. 官方更新日志

日志地址：

```text
https://download.omarea.com/sceneN1/SceneN1.logs.txt
```

观察结果：

- 日志中存在 `# SceneN1 2026.11` 正式版段落。
- 日志顶部同时出现更新日期的 `Scene N1 2026.12 Alpha1` 到 `Alpha6` 条目。
- 因而需要区分“日志里已经出现更新条目”和“官网稳定渠道当前推送的版本”：核对时首页按钮和版本接口仍是 **N1 2026.11**，不是 2026.12。

## 4. 官方包静态元数据

从官网入口经其版本接口对应的官方分享页获取，仅做只读元数据记录，不随仓库分发二进制。

| 字段 | 观察值 |
| --- | --- |
| 包名 | `com.omarea.vtools` |
| versionName | `N1 2026.11` |
| versionCode | `920261204` |
| minSdk | 26 |
| targetSdk | 36 |
| 官方 APK 大小 | 6,061,155 字节 |
| 官方 APK SHA-256 | `CD7B0B9CDCA75F371392ADDE91DBABC79D294CDE4A568A77E82518A08639CD77` |
| 官方APK MD5 | `3E33F5EAF671B1AA81466FC70B073962` |

哈希只用于识别这一份公开分发的官方包，方便复现“核对的是哪个版本”，不能替代官方签名验证。

## 5. 版本结论

**核对时官网最新稳定版已经是 Scene N1 2026.11。**

后续 `2026.12 Alpha*` 是日志中出现的更新开发条目；在官方稳定版本接口和首页下载按钮切过去之前，不应当把 Alpha 日志等同于稳定版已经推送。
