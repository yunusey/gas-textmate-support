# AT&T Syntax Support for Shiki.js Assembly

Currently, [Shiki.js](https://github.com/shikijs/shiki) only supports [Intel syntax](https://github.com/shikijs/textmate-grammars-themes/blob/b2b274b9ba764c5dae3772c05def3d7968183add/packages/tm-grammars/grammars/asm.json) for Assembly. This repository contains [`asm.tmLanguage.json`](./asm.tmLanguage.json), a TextMate grammar, that adds support for AT&T syntax. It is based on [@kapitche's Universal-Assembly-Syntax-Highlighting](https://github.com/haxo-games/Universal-Assembly-Syntax-Highlighting/), and I, more or less, fixed a few things to make it work with Shiki.js.

**Note:** I'm using this grammar on my website for syntax highlighting assembly code. You can see it in action here:
* [File Control (fcntl) Example](https://yunusey.dev/Operating-Systems/File-Control-(fcntl)#example)
* [Assembly Basics](https://yunusey.dev/Languages/Assembly/Assembly-Basics)

## Usage

### With Shiki.js

You can pass custom languages to the `createHighlighter` function. You can read more [here](https://shiki.style/guide/load-lang#load-custom-languages):

```js
import { createHighlighter } from "shiki";
import { readFileSync } from "fs";

// Load the AT&T Assembly grammar
const attAsmGrammar = JSON.parse(readFileSync("asm.tmLanguage.json", "utf8"));

// Create language registration
const attAsmLanguage = {
  name: "asm-att",
  scopeName: attAsmGrammar.scopeName,
  aliases: ["asm", "assembly", "x86", "x64"],
  ...attAsmGrammar,
};

const highlighter = await createHighlighter({
  langs: [attAsmLanguage],
  themes: ["github-light", "github-dark"],
});

const code = `
  movq %rsp, %rbp
  subq $16, %rsp
  movl $0, -4(%rbp)
`;

const html = highlighter.codeToHtml(code, {
  lang: "asm-att",
  theme: "github-light",
});
```

### With rehype-pretty-code

If you're using [rehype-pretty-code](https://github.com/atomiks/rehype-pretty-code) for syntax highlighting in markdown/MDX, you can add the custom language via the `getHighlighter` option:

````js
import rehypePrettyCode from "rehype-pretty-code";
import { createHighlighter } from "shiki";
import { readFileSync } from "fs";

// Load the AT&T Assembly grammar
const attAsmGrammar = JSON.parse(readFileSync("asm.tmLanguage.json", "utf8"));

// Create language registration
const attAsmLanguage = {
  name: "asm-att",
  scopeName: attAsmGrammar.scopeName,
  aliases: ["asm", "assembly", "x86", "x64"],
  ...attAsmGrammar,
};

const rehypeOptions = {
  theme: {
    light: "github-light",
    dark: "github-dark",
  },
  getHighlighter: async (options) => {
    return await createHighlighter({
      ...options,
      langs: [...(options.langs || []), attAsmLanguage],
    });
  },
};

// Use with your markdown processor
// Example with unified/remark
import { unified } from "unified";
import remarkParse from "remark-parse";
import remarkRehype from "remark-rehype";
import rehypeStringify from "rehype-stringify";

const processor = unified()
  .use(remarkParse)
  .use(remarkRehype)
  .use(rehypePrettyCode, rehypeOptions)
  .use(rehypeStringify);

const html = await processor.process("```asm\nmovq %rsp, %rbp\n```");
````

Now you can use `asm`, `asm-att`, `assembly`, `x86`, or `x64` as the language identifier in your code blocks to get AT&T syntax highlighting.

## Disclaimer

**Note:** This grammar has been updated with the assistance of AI. I have only verified that it parses correctly without performing formal tests. Use with caution and please report any issues you encounter.
