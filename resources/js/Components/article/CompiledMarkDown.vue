<template>
    <div
        class="CompiledMarkDown markdown-body"
        data-testid="compiledMarkDown"
        v-html="this.body"
    ></div>
</template>

<script>
import { marked } from "marked";
// import githubMarkdownCss from 'github-markdown-css';
import githubMarkdownCss from "github-markdown-css/github-markdown-light.css";
import sanitizeHtml from "sanitize-html";

// エンターで改行できるように設定
marked.setOptions({
    breaks: true,
    gfm: true,
});

// marked が出力する HTML のうち表示を許可するもの
const sanitizeOptions = {
    allowedTags: sanitizeHtml.defaults.allowedTags.concat([
        "img",
        "del",
        "input",
        "h1",
        "h2",
    ]),
    allowedAttributes: {
        ...sanitizeHtml.defaults.allowedAttributes,
        a: ["href", "name", "target", "title"],
        img: ["src", "alt", "title"],
        h1: ["id"],
        h2: ["id"],
        h3: ["id"],
        h4: ["id"],
        h5: ["id"],
        h6: ["id"],
        th: ["align"],
        td: ["align"],
        input: ["type", "checked", "disabled"],
        code: ["class"],
    },
};

const countNewlines = (str) => (str.match(/\n/g) || []).length;
const trailingNewlines = (raw = "") => countNewlines(raw.match(/\s*$/)[0]);

export default {
    data() {
        return {
            body: null,
        };
    },
    methods: {
        compileMarkDown(originalMarkDown = "") {
            const tokens = this.insertBlankLines(marked.lexer(originalMarkDown));

            // liタグ内にpタグが出力されて表示が崩れるので､リストは常に詰めて表示する
            marked.walkTokens(tokens, (token) => {
                if (token.type === "list") {
                    token.loose = false;
                    token.items.forEach((item) => (item.loose = false));
                }
            });

            // 変換後の HTML を無毒化する
            // (変換前にかけるとコード内の <script> などが消えてしまう)
            this.body = sanitizeHtml(marked.parser(tokens), sanitizeOptions);
        },
        // 連続改行を実現させるため､ブロック間の空行の数だけ <br> を入れる
        // トークン単位で入れるのでコードブロックやテーブルの中身には影響しない
        insertBlankLines(tokens) {
            const result = [];
            // 直前のブロックから続いている改行の数
            let newlines = 0;
            for (const token of tokens) {
                if (token.type === "space") {
                    newlines += countNewlines(token.raw);
                    continue;
                }
                if (result.length > 0) {
                    for (let i = 0; i < newlines - 1; i++) {
                        result.push({
                            type: "html",
                            raw: "",
                            pre: false,
                            text: "<br>",
                        });
                    }
                }
                result.push(token);
                newlines = trailingNewlines(token.raw);
            }
            result.links = tokens.links;
            return result;
        },
    },
};
</script>

<!-- なぜかわからないがscopedをつけたら中のh1タグなどが反応しない -->
<style lang="scss" scoped>
.CompiledMarkDown {
    padding-bottom: 2rem;
    word-break: break-word;
    overflow-wrap: normal;
    list-style-position: inside;
    background-color: #fcfcfc;
}
</style>
