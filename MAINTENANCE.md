# 丑象派软件源维护说明

本文档以当前仓库构建脚本为准。**插件分类由每个 DEB 的 Control 字段决定；维护仓库时不擅自修改 Section 或其他 Control 分类字段。**

## 目录约定

| 内容 | 路径 | 说明 |
| --- | --- | --- |
| 当前发布安装包 | `pool/main/` | 每个软件包保留当前发布版本 |
| 历史安装包 | `pool/old/插件名称/` | 仅存放需要继续提供下载的旧版 DEB |
| 插件图标 | `assets/icons/` | PNG、JPG、JPEG、WEBP |
| 插件资料 | `metadata/packages/` | 可选 JSON，以软件包标识对应 |

基础发布只需要有效的 `.deb`。图标和 JSON 资料均为可选项；没有资料时，构建脚本会读取 DEB Control 并生成基础详情。

## 图标规则

- 推荐使用英文文件名，避免部分软件包管理器对非 ASCII URL 路径兼容不一致。
- 推荐命名为完整软件包标识，例如 `com.example.demo.png`。
- 也可使用软件包标识最后一段或 DEB 的 `Name` 对应名称。
- 文件名匹配不区分大小写，并会忽略常见标点差异。
- JSON 中的 `插件图标` 路径优先；若未指定，则使用 DEB Control 的 `Icon` URL；两者都没有时才尝试自动匹配本地图片。
- 图标不是必需文件。不要用其他插件的图标代替缺失图标。

## 插件资料 JSON

在 `metadata/packages/` 中为插件建立一个 JSON 文件。文件名可以使用软件包标识，例如：

```json
{
  "软件包标识": "com.example.demo",
  "插件名称": "示例插件",
  "当前版本": "1.0",
  "插件图标": "assets/icons/com.example.demo.png",
  "插件介绍": "经确认的功能介绍。",
  "支持的系统": "已验证的系统范围",
  "更新日志": [
    {
      "版本": "1.0",
      "日期": "2026-12-15",
      "内容": ["首次发布"]
    }
  ]
}
```

填写原则：

- `软件包标识` 必须与 DEB 的 `Package` 完全一致。
- `当前版本` 应与正在发布的 DEB 版本一致。
- 介绍、系统兼容范围和更新日志只填写已确认的信息；未知内容留空或不填写，不推测。
- `插件图标` 使用仓库相对路径，并确保文件真实存在。
- 历史版本下载路径必须与仓库实际文件一致。

## 发布与索引

提交到 `main` 分支后，GitHub Actions 会扫描 `pool/main/` 和 `pool/old/`，读取每个 DEB 的真实 `Package`、`Version`、`Architecture`、依赖和 Control 字段，并生成：

- arm64 与 arm64e 独立 Packages 索引；
- 根目录兼容索引；
- 压缩索引和 Release 校验文件；
- Sileo 插件详情及网页详情。

支持架构为 `iphoneos-arm64`、`iphoneos-arm64e` 和 `all`。架构为 `all` 的包会进入两种架构索引。相同软件包标识、版本和架构不能重复。

不要手工修改自动生成的 Packages、Release 或详情文件。只有 GitHub Actions 的构建和 Pages 部署步骤都成功，才表示发布完成。

## 日常检查清单

1. DEB 文件名与内部 Package、Version、Architecture 是否一致。
2. 每个图标是否对应正确插件，图片是否可公开访问。
3. JSON 的软件包标识、版本和图标路径是否正确。
4. 是否存在重复版本、失效历史下载路径或无对应插件的图标。
5. Actions 是否成功完成索引构建和 Pages 部署。

## 安全与兼容性

- 整理仓库时不随意重打包或修改 DEB 内部 Control。
- 不改变用户自行填写的 Section、Depends、Architecture 等字段。
- 不删除当前发布包或历史包，除非明确确认其为重复或废弃文件。
- 当前 Release 未配置 GPG 签名密钥，因此属于未签名软件源。
