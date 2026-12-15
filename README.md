# 文献导航 · Local Paper Nav

## 论文找到了，上次组会做的那张表呢？

一篇英文论文、一份中文笔记、一张对照表，分散在三个文件夹里。打开一个 HTML 文件，搜一次 `探针间距`，就能把它们一起翻出来。**原文件不用挪，断网也能查。**

[**下载样板 ZIP**](https://github.com/pengzilong1234-dot/local-paper-nav/archive/refs/heads/main.zip)　·　[换成自己的文献](#换成自己的文献)　·　[English](#english)

解压后双击 `index.html`，点搜索框下的 **探针间距**，再点 **查看分析**。看看表里 10 mm 那一行。

![用探针间距搜到论文、笔记和对照表，打开分析后能看到三组间距的相位差，也可以从表格跳回论文。](.github/search.png)

## 半年后，你会用什么词搜它？

试试搜 `空间混叠`。那篇论文的中英文标题里都没有这个词。因为整理时把它加进了检索别名，论文和笔记都能找到。

给自己的资料起别名时，用大白话也行。上面那张表，我会记成 **“第三组怎么变负了”**。

| 还记得什么 | 试着搜 | 找到后可以做什么 |
| --- | --- | --- |
| 作者姓林，发在 PSST | `Lin PSST` | 点「详情 · 2 个文件」，看看同一篇文章的两个副本放在哪儿 |
| 组会上讲过呼吸振荡 | `呼吸振荡` | 从低频呼吸振荡那篇论文，翻到当时的汇报提纲 |

样板收录了 8 篇虚构论文和 3 份配套资料，供你试搜和预览。页面搜索已整理好的题录、别名和文件路径，不会扫描硬盘或检索 PDF 全文。

## 换成自己的文献

从允许交给编程助手处理的资料里，先挑两篇论文和一份笔记。把 `index.html` 放到它们的共同上级目录，用 Codex 或其他能读写本地文件的编程助手打开这个目录，粘贴下面这段话。

```text
参考 index.html，用当前目录里我指定的资料新建「我的文献导航.html」。
按研究问题归类，补上中文短标题和检索别名。不确定的内容留空。
用相对路径双向关联论文、笔记、分析和汇报，保留原文件和目录结构。
沿用 catalogData 结构，替换示例数据、提示和快捷词，设 demo 为 false。
不要发布资料或索引。最后检查链接，给我三个可以试搜的词。
```

打开新生成的页面，从论文点进笔记，再从笔记回到论文。能走通这一趟，就可以按同样的办法加下一批资料。

<details>
<summary><strong>想自己改 HTML？看这几个字段</strong></summary>

在副本里找到 `<script id="catalogData" type="application/json">`，对照已有的完整条目编辑。保留原有字段和数据类型。

| 字段 | 怎么填 |
| --- | --- |
| `label` 和 `aliases` | 一个好认的中文短标题，加上你习惯用的别名和检索词 |
| `topics` 和 `quick` | 在顶层定义主题和快捷词。每条记录的 `topics` 可以填多个主题编号 |
| `id` 和 `group` | 同一论文的副本沿用同一组标识。独立笔记、分析和汇报各用自己的标识 |
| `path` 和 `related` | 用相对 HTML 文件的路径，目录间用 `/`。`related` 填目标条目的完整相对路径。双向跳转要在两边都填 |
| `demo` | 顶层设为 `false` 后打开实际文件。另行替换页面里的“示例库”和“虚构示例”等固定文案 |

</details>

<details>
<summary><strong>收藏、换电脑和资料隐私</strong></summary>

可以给条目标星，在详情里把一篇论文设为“正在阅读”。记录保存在当前浏览器里。换电脑、换路径或清理浏览器前，先从侧栏导出 JSON。保留稳定的条目 ID，方便导入时匹配。

JSON 只包含阅读记录。迁移整个库时，请一并复制 HTML、原文和笔记，保留相对目录结构。不同浏览器可能会下载部分附件或交给本地程序打开。

请把个人库留在自己的设备上。使用编程助手前，确认资料允许交给该工具处理。提交反馈时用虚构条目复现，附浏览器版本、操作步骤、预期和实际结果即可。

</details>

## English

Local Paper Nav is a single offline HTML file that links papers to your notes, analyses and slides. [Download the demo](https://github.com/pengzilong1234-dot/local-paper-nav/archive/refs/heads/main.zip), unzip it and open `index.html`. Search for `Lin PSST` to see two copies of the same paper grouped together. The records are fictional. To build your own index, edit `catalogData` in a copy or ask a coding assistant to do it.

[MIT License](LICENSE) · [问题与建议](https://github.com/pengzilong1234-dot/local-paper-nav/issues)
