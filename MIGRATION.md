# 迁移到学院账号

本仓库按 ZGCA 学院开源管理要求，目标平台：

- GitHub：https://github.com/bjzgcai
- Gitee：https://z.gitee.cn/zgca

非涉密技术成果默认采用 **Apache License 2.0**（见 `LICENSE`、`NOTICE`）。

## GitHub

当前仓库：`giao-123-sun/treelaw-guides`  
目标仓库：`bjzgcai/treelaw-guides`

需要 `bjzgcai` 组织 owner 给当前账号 `giao-123-sun` 授予 **Create repositories** 权限，或在 GitHub 网页端直接 Transfer。

有权限后执行：

```bash
gh api -X POST repos/giao-123-sun/treelaw-guides/transfer -f new_owner=bjzgcai
```

转移后：

1. 在 `bjzgcai/treelaw-guides` 的 Settings → Pages 重新启用 Pages（Source: `main` / `/`）。
2. 新地址为 `https://bjzgcai.github.io/treelaw-guides/`。
3. 更新 README 里的在线地址和仓库地址。

## Gitee

目标：`z.gitee.cn/zgca/treelaw-guides`

需要在 `z.gitee.cn` 的 `zgca` 组织下新建空仓库，并给本机授权（SSH key 或私人令牌）。然后：

```bash
git remote add gitee https://z.gitee.cn/zgca/treelaw-guides.git
git push -u gitee main
```

如果使用 SSH：

```bash
git remote add gitee git@z.gitee.cn:zgca/treelaw-guides.git
git push -u gitee main
```

## 当前状态

- 本机 GitHub 登录账号为 `giao-123-sun`，对 `bjzgcai` 组织没有创建/转移仓库的管理员权限；
- 本机没有 `z.gitee.cn` 的 SSH key 或访问令牌，`git@z.gitee.cn` 返回 `Permission denied (publickey)`；
- 因此仓库目前仍在 `giao-123-sun/treelaw-guides`，等内容就绪后按上面的步骤迁移。
