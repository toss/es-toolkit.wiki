# 感谢您有兴趣为我们的库做出贡献！

我们正在构建一个名为`es-toolkit/compat`的[兼容层](https://es-toolkit.slash.page/compatibility.html)，它的工作方式与`lodash`完全相同，使迁移变得更加容易。以下是您可以提供帮助的方式：

## 1. 选择一个要实现的函数

查看[这个GitHub问题](https://github.com/toss/es-toolkit/issues/91)以找到仍需要实现的函数。浏览子问题以找到一个您感兴趣的函数。

<img width="803" alt="find-a-function" src="https://github.com/user-attachments/assets/e0e3e7bb-7720-4b4e-a245-c9a364f8fa36" />

## 2. 了解函数的工作原理

在编码之前，请确保您通过查看以下内容完全了解函数的行为：

- [Lodash文档](https://lodash.com/docs/4.17.15)
- [@types/lodash中的类型定义](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/lodash)
- [Lodash的`v5-wip`分支中的测试代码](https://github.com/lodash/lodash/tree/v5-wip)

Lodash的`v5-wip`分支中的测试文件命名为`{functionName}.test.js`，对于理解预期行为至关重要。

<img width="831" alt="read-test" src="https://github.com/user-attachments/assets/6428cc4e-419f-40cc-98fe-4262f4dc5d38" />

## 3. 实现并测试您的函数

将您的实现添加到[compat目录](https://github.com/toss/es-toolkit/tree/main/src/compat)。

为了进行测试，从[Lodash的`v5-wip`分支](https://github.com/lodash/lodash/tree/v5-wip)复制测试代码，以确保100%兼容。

### 实现检查清单：

- 您的函数签名是否与@types/lodash中的类型匹配？
- 您是否已从Lodash复制测试代码以验证相同的行为？

## 4. 添加JSDoc注释

为您的函数添加清晰的JSDoc注释，并附带有用的示例。您可以使用AI工具，使用类似这样的提示：

```
为每个函数声明添加JSDoc注释，在每个函数中包含有用的示例。用markdown打印代码。
{您的代码放在这里}
```

## 5. 创建文档

我们需要多种语言的文档文件。如果您的代码在`./src/array/test.ts`中，则创建以下位置的文档：

- 英语：`./docs/reference/array/test.md`
- 中文（简体）：`./docs/zh_hans/reference/array/test.md`
- 日语：`./docs/ja/reference/array/test.md`
- 韩语：`./docs/ko/reference/array/test.md`

### 使用我们的文档生成器

为了使这更容易，我们创建了一个自动化脚本。首先，如果您还没有安装[Deno](https://deno.com)：

```sh
curl -fsSL https://deno.land/install.sh | sh
```

然后运行我们的文档生成器：

```sh
# 从存储库根目录运行
deno run -A ./.scripts/docs/generate-docs.mts
```

### 翻译文档

由于我们的库在全球范围内使用，我们重视翻译。如果您有OpenAI API密钥，可以自动化翻译：

```sh
OPENAI_API_KEY=your_key_here deno run -A ./.scripts/docs/generate-docs.mts
```
