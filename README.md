# 卡图切换（card_art）

KARDS 的 [kmod](https://github.com/CCB-TEAM/kmod-docs) 模组：在卡牌详情页切换卡图。

- 导入自己的图片，导入时可裁切为 1:1
- 导入 GIF 做动态卡图，同样可以裁切
- 卡图包管理：搜索、预览、启用停用、重命名、删除、导出和导入 `.artpack`

![预览](card_art/cover.jpg)

需要 kmod 加载器 0.4.0 或更高版本，支持 Android 和 Windows。

## 安装

在 KMod Launcher 的“发现”页里安装，或下载 [发布页](../../releases) 的 `.kmod` 文件放进 `kmod/mods/`。

卡图只改本机显示。请只导入你有权使用的图片。

## 发布新版本

改 `card_art/mod.json` 里的 `version`，然后推送同名标签（例如 `v0.2.1`），GitHub Actions 会打包并创建 Release。
