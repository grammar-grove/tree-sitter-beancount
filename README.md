# tree-sitter-beancount

[![CI](https://github.com/grammar-grove/tree-sitter-beancount/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-beancount/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Beancount, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [polarmutex/tree-sitter-beancount](https://github.com/polarmutex/tree-sitter-beancount) and detached from its fork network. Upstream changes are
merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Limitations

- A metadata value that is a bare currency (`kk: USD`) is an `account`: the two are the same text, and telling them
  apart would change the tree of files that parse today. The `currency:` key is the exception.
- The deprecated `|` between payee and narration is not recognized.
- A line starting with text that is not a date, directive, flag or headline is an error.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
