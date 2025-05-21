修改 packages/search-box/psckage.json 中的版本号

> 发正式包之前务必先发 alpha 版本先验证清楚

## 自动发包（推荐）

打一个 tag(比如 `v0.1.1`) 之后，会自动发包。

```bash
git tag -a v0.1.1 -m "release v0.1.1"

git push origin v0.1.1
```

## 手动发包

也可以执行以下命令手动发包。

```bash
pnpm build

pnpm pub
```
