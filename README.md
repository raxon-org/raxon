# Raxon

Raxon templates are text files (`.rax`) with tags between `{{` and `}}`, written much like PHP. This repository has two command
line programs for them, written in Rust without external dependencies:

| Program | What it does |
|---|---|
| `compile` | Runs a template and gives its output, such as an HTML page. |
| `tokenize` | Turns a template into JSON tokens for other programs. It never executes anything. |

## Example

`page.rax`:

```
{{$user = ['name' => 'Ada', 'langs' => ['PHP', 'Rust']]}}
<h1>{{$user.name|>greet:'Hello'}}</h1>
{{if(count($user.langs) > 0)}}
<ul>
{{foreach($user.langs as $lang)}}
    <li>{{$lang}}</li>
{{/foreach}}
</ul>
{{/if}}
{{code}}
for ($i = 1; $i <= 3; $i++) {
    echo $i . ' ';
}
{{/code}}
```

`Function/greet.rax`, a function of your own in the folder `Function` next to the template:

```
// greet($name, $word): a greeting
function(string $name, string $word = 'Hi'): string {
    return $word . ', ' . $name . '!';
}
```

`compile page.rax` gives:

```
<h1>Hello, Ada!</h1>
<ul>
    <li>PHP</li>
    <li>Rust</li>
</ul>
1 2 3 
```

## Install

Download the programs from the [releases](https://github.com/raxon-org/raxon/releases). They are for Linux:

| File | For |
|---|---|
| `compile-linux-x86_64`, `tokenize-linux-x86_64` | Intel/AMD, 64-bit |
| `compile-linux-aarch64`, `tokenize-linux-aarch64` | ARM, 64-bit |
| `compile-functions.tar.gz` | The [external functions](Docs/compile/functions.md#external-functions), such as `trim` and `debug` |

```sh
chmod +x compile-linux-x86_64
mv compile-linux-x86_64 compile
tar xzf compile-functions.tar.gz      # makes the folder Function: put it next to your templates
./compile page.rax
```

Or [build them yourself](#build).

## Usage

```sh
compile page.rax                                   # the output on the screen
compile page.rax page.html                         # the output into a file
compile page.rax -data=config.json -set=name=Ada   # with configuration and a variable
compile page.rax -functions=path/to/Function       # with functions from another folder

tokenize page.rax page.json                        # formatted JSON into a file
tokenize page.rax -compact                         # JSON on one line
compile page.json page.html                        # run a template that is already tokenized
```

All options: [`compile`](Docs/compile/main.rs.md) and [`tokenize`](Docs/tokenize/main.rs.md).

> `compile` runs what is in the template, and `require` can read other files. Only run templates you trust.

## Differences from PHP

PHP is the reference, but a few things work differently on purpose:

- A dot in a variable name goes to a key: `$user.name`.
- `+` joins when one side is text: `'5' + 1` is `51`.
- Booleans print as `true` and `false`.
- In code, `if`, `else`, `foreach`, `for`, `while` and `switch` always need `{` and `}`.
- A function must have a return type.

The [full list](Docs/compile/README.md#known-differences-from-php) is in the documentation.

## Documentation

- [The template language](Docs/compile/template.md)
- [Functions](Docs/compile/functions.md): built in, external, and how to write your own
- [`compile`](Docs/compile/README.md) and [`tokenize`](Docs/tokenize/README.md): how they work, file by file
- [The JSON format](Docs/tokenize/json-format.md) of `tokenize`

## Build

You need [Rust](https://rustup.rs). There is no `Cargo.toml` in the main folder: run `cargo` in the folder of a crate.

```sh
cd Rust/compile                # or Rust/tokenize
cargo build --release          # makes target/release/compile
cargo test
```

| Folder | What it is |
|---|---|
| `Rust/compile` | The program `compile` and the library `raxon_compile`. Uses the other two. |
| `Rust/tokenize` | The program `tokenize` and the library `raxon_tokenize`. |
| `Rust/data` | The library `raxon_data`: values and the paths to them, such as `user.name`. |

How to build for ARM is in [Cargo.toml.md](Docs/compile/Cargo.toml.md).

## License

[MIT](LICENSE)
