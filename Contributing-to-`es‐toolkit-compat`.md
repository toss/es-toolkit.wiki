[한국어](https://github.com/toss/es-toolkit/wiki/es%E2%80%90toolkit-compat에-기여하기) | [简体中文](https://github.com/toss/es-toolkit/wiki/对-es%E2%80%90toolkit-compat-的贡献) | [日本語](https://github.com/toss/es-toolkit/wiki/es%E2%80%90toolkit-compat-への貢献)

Thanks for your interest in contributing to our library!

We're building a [compatibility layer](https://es-toolkit.slash.page/compatibility.html) called `es-toolkit/compat` that works exactly like `lodash`, making migration easier. Here's how you can help:

## 1. Choose a function to implement

Check out [this GitHub issue](https://github.com/toss/es-toolkit/issues/91) to find functions that still need implementation. Look through the sub-issues to find one that interests you.

<img width="803" alt="find-a-function" src="https://github.com/user-attachments/assets/e0e3e7bb-7720-4b4e-a245-c9a364f8fa36" />

## 2. Understand how the function works

Before coding, make sure you understand exactly how the function behaves by checking:
- [Lodash documentation](https://lodash.com/docs/4.17.15)
- [Type definitions in @types/lodash](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/lodash)
- [Test code in Lodash's `v5-wip` branch](https://github.com/lodash/lodash/tree/v5-wip)

The test files in Lodash's `v5-wip` branch are named `{functionName}.test.js` and are crucial for understanding the expected behavior.

<img width="831" alt="read-test" src="https://github.com/user-attachments/assets/6428cc4e-419f-40cc-98fe-4262f4dc5d38" />

## 3. Implement and test your function

Add your implementation to the [compat directory](https://github.com/toss/es-toolkit/tree/main/src/compat).

For testing, copy the test code from [Lodash's `v5-wip` branch](https://github.com/lodash/lodash/tree/v5-wip) to ensure 100% compatibility.

### Implementation checklist:
- Does your function signature match the type in @types/lodash?
- Have you copied the test code from Lodash to verify identical behavior?

## 4. Add JSDoc comments

Add clear JSDoc comments to your functions with helpful examples. You can use an AI tool with a prompt like:

```
Add JSDoc comments to each function declaration, including helpful examples in each one. Print the code in markdown.

{Your code here}
```

## 5. Create documentation

We need documentation files in multiple languages. If your code is in `./src/array/test.ts`, create docs at:
- English: `./docs/reference/array/test.md`
- Korean: `./docs/ko/reference/array/test.md`
- Japanese: `./docs/ja/reference/array/test.md`
- Chinese (simplified): `./docs/zh_hans/reference/array/test.md`

### Using our doc generator

To make this easier, we've created an automated script. First, install [Deno](https://deno.com) if you don't have it:

```sh
curl -fsSL https://deno.land/install.sh | sh
```

Then run our doc generator:

```sh
# Run from the repository root
deno run -A ./.scripts/docs/generate-docs.mts
```

### Translating documentation

We value translations since our library is used globally. If you have an OpenAI API key, you can automate translations:

```sh
OPENAI_API_KEY=your_key_here deno run -A ./.scripts/docs/generate-docs.mts
```