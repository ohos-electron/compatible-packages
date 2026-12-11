# compatible-packages

已在鸿蒙 PC 的 Electron 34 上验证通过的 npm 包列表。这些包可直接在该 Electron 环境中使用，无需额外适配。

## 📊 统计摘要

> 更新日期：2026-12-11 | 兼容包总数：**851** | 版本记录总数：**857**

## 🔍 在线查询

👉 **[点击打开搜索页](https://ohos-electron.github.io/compatible-packages/)**（支持按包名搜索 + 按字母浏览）

**按字母浏览**（GitHub Markdown 表格）：

| 字母 | 版本记录数 | 浏览表格 |
|------|------------|---------|
| A | 37 | [A](data/a.md) |
| B | 30 | [B](data/b.md) |
| C | 50 | [C](data/c.md) |
| D | 39 | [D](data/d.md) |
| E | 48 | [E](data/e.md) |
| F | 23 | [F](data/f.md) |
| G | 17 | [G](data/g.md) |
| H | 25 | [H](data/h.md) |
| I | 30 | [I](data/i.md) |
| J | 26 | [J](data/j.md) |
| K | 7 | [K](data/k.md) |
| L | 31 | [L](data/l.md) |
| M | 63 | [M](data/m.md) |
| N | 20 | [N](data/n.md) |
| O | 20 | [O](data/o.md) |
| P | 50 | [P](data/p.md) |
| Q | 11 | [Q](data/q.md) |
| R | 65 | [R](data/r.md) |
| S | 72 | [S](data/s.md) |
| T | 74 | [T](data/t.md) |
| U | 26 | [U](data/u.md) |
| V | 55 | [V](data/v.md) |
| W | 10 | [W](data/w.md) |
| X | 18 | [X](data/x.md) |
| Y | 7 | [Y](data/y.md) |
| Z | 3 | [Z](data/z.md) |

> 💡 在表格页面中可使用浏览器 `Ctrl+F` 搜索包名。

## ⚠️ 免责声明

兼容性验证结果由 AI 自动验证生成，可能存在部分与实际不符的情况。如发现错误，欢迎 [提交 Issue](https://github.com/ohos-electron/compatible-packages/issues) 反馈。

## 📁 项目结构

```
├── index.html               # GitHub Pages 搜索页
├── gen_packages.py          # 数据生成脚本
└── data/
    ├── index.json           # 索引（包总数、版本记录总数、各文件记录数）
    ├── *.md                 # Markdown 表格（GitHub 在线浏览）
    └── *.jsonl              # JSONL 格式（命令行 grep/jq 查询）
```

## 📖 使用方式

### 命令行查询

```bash
git clone https://github.com/ohos-electron/compatible-packages.git
cd compatible-packages

# 模糊搜索
grep "lodash" data/l.jsonl

# 精确搜索（scoped 包按 @ 后的首字母分组）
jq -c 'select(.name == "lodash")' data/l.jsonl
jq -c 'select(.name == "@electron/remote")' data/e.jsonl
```

### 程序中引用

```javascript
const fs = require('fs');
const packages = fs.readFileSync('data/l.jsonl', 'utf8')
  .trim().split('\n').map(JSON.parse);
```

每条记录对应一个包的一个版本。同一个包有多个通过验证的版本时，每个版本各占一行。
每条记录有 `name`、`version`；已确认可在对应进程使用时，还有 `"main": true`（主进程）/ `"renderer": true`（渲染进程）。没有这两个字段表示进程未标注，不代表不兼容。
导入时，进程列的「是」和「可用」均识别为已确认可用，其他值不生成兼容标记。

## 🔧 数据更新

```bash
# 1. 准备新的分析结果 xlsx（sheet「包结论汇总」，含「状态」「包名」「版本」「生成时间」列，可选「主进程」「渲染进程」列）
# 2. 把历次分析结果 xlsx 全部传入（新结果追加在最后）
#    每个包的每个版本取「生成时间」最新的一行，状态为「通过」才收录
python3 gen_packages.py <xlsx> [<xlsx> ...] --repo ohos-electron/compatible-packages --electron 34
# 3. 提交
git add -A && git commit -m "update: 更新兼容包列表"
git push
```
