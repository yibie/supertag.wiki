## 概述

Org SuperTag Query 提供了两种不同的查询方式：

1. **文件内查询表达式** - 在 org 文件中直接写查询表达式，执行后结果直接插入到文件中。
2. **交互式查询检索** - 通过交互式界面进行搜索，在专门的缓冲区中显示结果。

## 文件内查询表达式

这种方式允许你在 org 文件中直接嵌入查询表达式，执行后结果会直接插入到文件中。

### 基本语法

```org
#+BEGIN_SRC org-supertag-query
查询表达式
#+END_SRC
```

### 示例

#### 简单标签查询

```org
#+BEGIN_SRC org-supertag-query
(tag "project")
#+END_SRC
```

#### 复杂条件查询

```org
#+BEGIN_SRC org-supertag-query
(and (tag "work") (field "status" "done"))
#+END_SRC
```

#### 关键词搜索

```org
#+BEGIN_SRC org-supertag-query
(term "idea")
#+END_SRC
```

#### 排除特定标签

```org
#+BEGIN_SRC org-supertag-query
(not (tag "archive"))
#+END_SRC
```

### 使用方法

1. 在 org 文件中插入查询块。
2. 将光标放在查询块内。
3. 按 `"C-c C-c"` 执行查询。
4. 结果会直接插入到查询块下方。

### 快捷键

- `"C-c C-c"` : 执行当前查询块。
- `"M-x org-supertag-insert-query-block"` : 交互式地插入一个新的查询块。

## 交互式查询检索

这种方式通过交互式界面进行搜索，结果显示在专门的查询结果缓冲区中。

### 关键词搜索

#### 使用方法

1. 调用 `"M-x org-supertag-query-interactive"` 或 `"M-x org-supertag-query"`。
2. 输入关键词（多个关键词用空格分隔）。
3. 在专门的查询结果缓冲区中查看结果。
4. 可以进行选择、导航、导出等操作。

#### 示例关键词

- `"project"` - 搜索包含 "project" 的节点。
- `"idea work"` - 搜索同时包含 "idea" 和 "work" 的节点。
- `"urgent"` - 搜索包含 "urgent" 的节点。

### S 表达式搜索

#### 使用方法

1. 调用 `"M-x org-supertag-query-interactive-sexp"`。
2. 输入 S 表达式查询。
3. 在专门的查询结果缓冲区中查看结果。
4. 可以进行选择、导航、导出等操作。

#### 示例 S 表达式

- `"(tag "project")"` - 搜索带有 "project" 标签的节点。
- `"(and (tag "work") (field "status" "done"))"` - 搜索同时满足两个条件的节点。
- `"(not (tag "archive"))"` - 搜索没有 "archive" 标签的节点。

### 快捷键

- `"C-c C-q"` - 启动关键词交互式查询。
- `"C-c C-s"` - 启动 S 表达式交互式查询。

### 查询结果操作

在查询结果缓冲区中，你可以：

- `"n/p"` - 导航到下一个/上一个结果。
- `"SPC"` - 切换选中状态。
- `"RET"` - 访问选中的节点。
- `"i"` - 在原始位置插入选中的节点链接。
- `"e f"` - 导出到指定文件。
- `"e n"` - 导出到新文件。
- `"q"` - 退出查询结果缓冲区。

## 查询表达式语法

### 基本查询

- `"(tag "标签名")"` - 按标签查询。
- `"(property "属性名" "属性值")"` - 按属性查询。
- `"(term "关键词")"` - 在节点的标题和内容中进行全文搜索。

### 逻辑操作

- `"(and 表达式1 表达式2 ...)"` - 逻辑与。
- `"(or 表达式1 表达式2 ...)"` - 逻辑或。
- `"(not 表达式)"` - 逻辑非。

### 按时间查询

现在，您可以在查询中加入时间条件，以检索在特定日期之前、之后或某个时间段内创建的节点。

#### 操作符

- `"(before "日期")"`：查找在此日期之前创建的节点。
- `"(after "日期")"`：查找在此日期之后创建的节点。
- `"(between "开始日期" "结束日期")"`：查找在两个日期之间创建的节点。

#### 日期格式

日期参数可以是以下三种格式之一：
- **绝对日期**：使用 `""YYYY-MM-DD""` 格式的字符串。
- **相对日期**：由"+"或"-"、数字和单位组成的字符串，用于表示相对于当前时间的偏移量。
- **当前时间**：使用字符串 `"now"`。

### 语法说明

查询表达式中的所有字符串参数都必须使用双引号（`"`）包围。

### 示例

#### 查找所有工作项目

```org
#+BEGIN_SRC org-supertag-query :results raw
(and (tag "work") (tag "project"))
#+END_SRC
```

#### 查找已完成的任务

```org
#+BEGIN_SRC org-supertag-query :results raw
(and (tag "task") (field "status" "done"))
#+END_SRC
```

#### 查找上周创建的所有笔记

```org
#+BEGIN_SRC org-supertag-query :results raw
(between "-7d" "now")
#+END_SRC
```

#### 查找2023年之后创建的、关于 Emacs 的所有项目

```org
#+BEGIN_SRC org-supertag-query :results raw
(and
  (tag "project")
  (term "Emacs")
  (after "2023-12-31"))
#+END_SRC
```

## 注意事项

1. 确保数据库已经初始化并包含数据 (`"M-x org-supertag-sync"`).
2. **文件内查询表达式**使用 S-expression 语法，并推荐使用 `"M-x org-supertag-insert-query-block"` 命令来创建，以确保结果中的链接可点击。
3. **交互式查询检索**使用简单关键词搜索。
4. S-表达式中的所有字符串参数（如标签名、属性值、日期等）都必须用双引号（`"`）包围。
