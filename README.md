# Treelaw 法律指引库

中国法律指引、指导性案例、审判指引、监管指南与官方文件的公开索引。**2,213 条记录，108 份官方附件。**

这个仓库从 Treelaw 资源馆的「指引库」单独拆出，目的是让指引数据可以独立检索、引用、复用和提交修订。

- 在线浏览：https://giao-123-sun.github.io/treelaw-guides/
- 仓库：https://github.com/giao-123-sun/treelaw-guides

在线版使用 Treelaw 资源馆同款版式与品牌，只保留指引库；Skill、模板、书籍等未开源内容不在本仓库。

## 内容

| 类型 | 条数 |
|---|---:|
| 国别指南 | 807 |
| 指导性案例 | 535 |
| 指导意见 | 301 |
| 审判指引 | 300 |
| 监管指南 | 80 |
| 办事指南 | 69 |
| 仲裁规则 | 32 |
| 操作指引 | 19 |
| 会议纪要 | 10 |
| 合规指引 | 8 |
| **合计** | **2,213** |

发布机关 116 个，主要包括：

| 机关类型 | 条数 |
|---|---:|
| 国务院部门 | 946 |
| 最高人民法院 | 444 |
| 最高人民检察院 | 387 |
| 地方法院 | 282 |
| 其他 | 41 |
| 仲裁机构 | 32 |
| 律师协会 | 16 |
| 地方政府部门 | 12 |
| 标准化组织 | 1 |

## 权利状态与许可（重要）

| `rights` | 条数 | 能否转载 | 说明 |
|---|---:|---|---|
| `official` | 1,356 | 可复制、可下载 | 国家机关发布的立法、行政、司法性质文件；依《著作权法》第五条不受版权保护。其中 108 条附原件。 |
| `publication` | 808 | 只索引，不转载 | 出版物、报告、书籍；著作权归原出版者。只保留书目信息、摘要和原文链接。 |
| `association` | 48 | 只索引，不转载 | 律协、行业协会文件；是否可转载未逐件确认，保守处理为只链接。 |
| `standard` | 1 | 只索引，不转载 | 标准文本，受版权保护。 |

- **元数据与代码**（`index.html`、`data/`、生成脚本）：统一采用 **Apache License 2.0**，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
- **官方附件**（`files/` 下 108 份 PDF/DOCX/WPS）：属于官方文件，可复制、下载、再分发；请保留原发布机关与来源链接。
- **非官方正文**：不在本仓库中；请到 `sourcePage` 指向的原发布机构阅读。

## 目录结构

```
treelaw-guides/
├─ index.html                 # 单页检索界面（Treelaw 同款版式）
├─ assets/                    # Treelaw 样式与 logo（仅品牌展示）
├─ data/
│  ├─ guides.json             # 2,213 条完整元数据
│  ├─ guides.csv              # 同上的 CSV（UTF-8 BOM）
│  └─ attachments.json        # 108 份附件的清单
├─ files/<guide-id>/          # 108 份官方原件
├─ LICENSE                    # Apache License 2.0
├─ NOTICE                     # 归属声明
├─ LICENSE-DATA.md            # Apache-2.0（元数据）+ 内容例外
└─ README.md
```

## 数据字段

| 字段 | 含义 |
|---|---|
| `id` | 稳定 ID，用于 URL 和附件目录 |
| `title` | 标题 |
| `issuer` / `issuerType` | 发布机关 / 机关类型 |
| `kind` / `area` | 指引类型 / 法律领域 |
| `issued` / `effective` | 发布日 / 生效日 |
| `docNumber` | 文号 |
| `status` / `statusNote` | 效力状态与说明 |
| `rights` / `hostable` | 权利状态 / 是否可托管 |
| `sourcePage` | 官方原文页 |
| `summaryZh` | 编辑整理的中文摘要（不是原文） |
| `points` | 要点列表 |
| `keywords` | 关键词 |
| `files` | 附件：`{format, url, path, sha256, bytes, label}` |
| `country` | 国别指南适用国家 |

## 本地查看

```bash
# 直接双击 index.html，或起一个静态服务
python -m http.server 8000
# 打开 http://127.0.0.1:8000/
```

筛选：标题/机关/摘要/关键词、类型、机关类型、领域、权利状态、年份、仅有附件。点标题看摘要、要点、原文和附件。

## 维护与开源平台

本仓库按 ZGCA 学院开源要求管理，非涉密技术成果默认采用 **Apache License 2.0**。

- GitHub 组织：https://github.com/bjzgcai
- Gitee 组织：https://z.gitee.cn/zgca
- 当前 GitHub 镜像：https://github.com/giao-123-sun/treelaw-guides（待迁移到 `bjzgcai` 组织）

## 来源与更新

- 数据来自最高人民法院、最高人民检察院、国务院部门、地方法院、律师协会、仲裁机构等公开页面，每条记录保留 `sourcePage`。
- 摘要为编辑整理，不是原文；引用、适用前请以官方原文和现行有效版本为准。
- 本次快照：2026-12-01。
- 发现错漏、失效链接或新指引，欢迎提 Issue / PR，附官方链接和文号。

## 免责声明

本仓库是法律信息的索引目录与公开文件归档指引，不构成法律意见。官方文件可能被修订或废止，使用前请核对 `status`、`statusNote` 和原发布机关的最新文本。
