You need to configure your language client plugin to send initialization options to the ccls process (the language server).

Each language client has its own way to specify initialization options. ccls supports a command line option `--init`:

* zsh: `--init='{"index": {"comments": 2}}'`

## `cacheDirectory`

It points to a directory (relative or absolute) storing indexing files so that next time ccls can load these indexing results without full indexing.

If empty, cache will be stored in memory.

## `clang.extraArgs` `clang.excludeArgs`

Additional arguments or excluded arguments for `compile_commands.json` entries.

## `diagnostics.onOpen: true` `diagnostics.onChange: true` `diagnostics.onSave: false`

By default, diagnostics are emitted when opening a document or a change is made.
Diagnostics require parsing the document. If it is slow for you, consider:

```javascript
{
  "diagnostics": {
    "onChange": false,
    "onSave": true
  }
}
```

## `index.threads`: number of indexer threads

If `index.threads` is 0, use `std::thread::hardware_concurrency()`. If you want to control peak memory usage, set it to a small integer.

## `index.comments`: index comments

- `0`, don't index comments
- `1`, index Doxygen comment markers
- `2`, default, use `-fparse-all-comments` and recognize plain `//` `/* */` besides Doxygen comment markers

With the value larger than 0, ccls will index comments associated with functions/types/variables (macros are not handled).

This feature requires UI support as multi-line hover results poses a problem to editors:

* Emacs
  + lsp-ui-doc https://github.com/emacs-lsp/lsp-ui
  + lsp-mode eldoc  See https://github.com/emacs-lsp/lsp-mode/pull/224
* Vim
  + LanguageClient-neovim: preview window

## `index.multiVersion`: index a file in each translation unit that includes it

It is 0 by default which is sensible for common usage: it reduces memory footprint.
If both `a.cc` and `b.cc` include `a.h`, there is only one indexed version of `a.h`.

But for dependent name lookup, or references in headers that may change depending on other macros, etc,
you may want to index a file multiple times to get every possible cross reference.
Set the option to 1 but be cautious that it may increase index file sizes a lot.
You usually want to use `index.multiVersionBlacklist` to exclude system headers.

```javascript
{
  "index": {
    "multiVersion": 1,
    "multiVersionBlacklist": ["^/usr/include"]
  }
}
```

## `index.onChange`: re-index for every change

It is `false` by default which means to re-index when a document is saved.
Set it to `true` to re-index for every change to a document.

The performance may suffer a lot.

This is best used in conjunction with empty empty `cacheDirectory` to avoid writing cache files:
```javascript
{
  "cacheDirectory": "",
  "index": {"onChange": true}
}
```

## `cacheFormat`: serialization format of cache files

Two cache serialization formats are supported.

```json
"cacheFormat": "binary"
"cacheFormat": "json"
```

`"binary"` uses a compact binary serialization format which typically takes only 60% of the corresponding JSON size, but is difficult to inspect. It does not store map keys and you need to re-index whenever a struct member has changed.

`"json"` generates `cacheDirectory/.../xxx.json` files which can be pretty printed with jq.

## `completion.filterAndSort`: completion filtering and sorting

ccls filters and sorts completions to try to be nicer to clients that can't handle big numbers of completion candidates. This behaviour can be disabled by specifying `false` for the option.

This option is the most useful for LSP clients that implement their own filtering and sorting logic.
