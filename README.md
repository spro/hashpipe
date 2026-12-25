# hashpipe

Hashpipe is an experimental JSON-based shell. Imagine that Bash was designed for manipulating web APIs instead of a filesystem.

**[Try it in your browser →](https://spro.github.io/hashpipe/)**

Featuring:

* JSON-typed input & output (strings, numbers, objects, and arrays)
* Alternative piping constructs (like the parallel pipe `||`, sequential pipe `|=`, and error pipe `|?`)
* First-class functions (lambda literals like `{| * 2 }` and named commands via `def`)
* Modular design (`use` modules to unlock namespaced commands like `http.get` and `files.cat`)

## Getting started


### Installation

```hashpipe
$ npm install -g hashpipe
$ hashpipe
#|
```

### At a glance

Bash-like command pipelines

```hashpipe
#| use files
#| files.cat names.txt | split '\n' | match John | sort
[ 'John Adams',
  'John King',
  'John Lee',
  'John Mitchell' ]
```

[Parallel and series pipes](https://github.com/spro/hashpipe/blob/master/docs/Syntax.md#pipelines) to map commands over arrays

```hashpipe
#| [1, 3, 4, 12] || * 5
[ 5, 15, 20, 60 ]

#|  echo john jacob jingleheimer | split ' ' || upper
[ 'JOHN', 'JACOB', 'JINGLEHEIMER' ]
```

Special [`@` syntax](https://github.com/spro/hashpipe/blob/master/docs/Syntax.md#at-expressions) for traversing JSON objects and arrays

```hashpipe
#| ['a', 'b', 'c'] @ 0
'a'

#| {name: "George", age: 55} @ name
'George'

#| [{name: "Fred"}, {name: "Jerry"}, {name: "Tim"}] @ :name
[ 'Fred', 'Jerry', 'Tim' ]
```

[Lambdas and named functions](https://github.com/spro/hashpipe/blob/master/docs/Syntax.md#functions) for reusable pipelines

```hashpipe
#| [1, 2, 3] | map {| * 2 }
[ 2, 4, 6 ]

#| def dog-years { $n | $n * 7 }
#| dog-years 6
42

#| 6 | dog-years
42
```

Designed for easy interaction with JSON APIs

```hashpipe
#| use http
#| http.get https://api.github.com/repos/spro/hashpipe @ {name, language, stars: stargazers_count}
{ name: 'hashpipe', language: 'TypeScript', stars: ... }
```

## Learning more

Start with the core docs:

* [Syntax crash course](https://github.com/spro/hashpipe/blob/master/docs/Syntax.md) for the language
* [Command reference](https://github.com/spro/hashpipe/blob/master/docs/Commands.md) for builtins and bundled modules
* [Cookbook](https://github.com/spro/hashpipe/blob/master/docs/Cookbook.md) for common workflows

Then try one of the Hashpipe walkthroughs to see it in action:

* [What's the weather like at Google?](https://github.com/spro/hashpipe/blob/master/docs/walkthroughs/GoogleWeather.md)
* [Exploring Hacker News with Hashpipe](https://github.com/spro/hashpipe/blob/master/docs/walkthroughs/HN.md)

## Extending hashpipe

Commands take `(inp, args, ctx)` and return a value or a promise.
Modules are TypeScript files that export these functions. The
[module-author guide](https://github.com/spro/hashpipe/blob/master/docs/Modules.md)
covers the contract, namespacing, async commands, and accepting lambdas.
