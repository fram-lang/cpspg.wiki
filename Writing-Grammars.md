`cpspg` operates on `.mly` files with a format similar to the one supported by [ocamlyacc](https://ocaml.org/manual/5.3/lexyacc.html) and [Menhir](https://gallium.inria.fr/~fpottier/menhir/).

# Lexical Conventions

A `.mly` file can contain whitespaces and OCaml-style comments (`(* ... *)`), which can appear anywhere and are ignored.

**Terminal Names**: Must start with an upper-case letter but can contain any letter, digit, or underscore. Token names must be valid OCaml constructor names.

**Non-terminal Names**: Must start with a lower-case letter or underscore but can also contain any letters, digits, or underscores. Non-terminals must be valid OCaml identifiers.

# File Structure

A `.mly` file consists of two parts: declarations and grammar rules. These sections are separated by a single `%%` token.

# Declarations

The first part of the `.mly` file consists of an arbitrary number of declarations, which can appear in any order. Each declaration starts with a `%` sign. Below are the different types of declarations supported:

## `%{ ... %}`

This declaration is used to include arbitrary OCaml code. The code within `%{` and `%}` is copied verbatim into the generated parser file. It is often used to define helper functions or include necessary modules.

## `%token<type> T1 T2 T3`

This declaration is used to define terminal symbols (tokens). Each `%token` declaration consists of the `%token` keyword, an optional type for the semantic value (enclosed in `<` and `>`), and one or more token names. Each token name must start with an upper-case letter.

## `%start<type> S1 S2 S3`

This declaration is used to define entry points for the parser. Each `%start` declaration consists of the `%start` keyword, an optional type for the semantic value (enclosed in `<` and `>`), and one or more non-terminal names.

Note: Unlike in `ocamlyacc` and `Menhir`, type declarations are optional and only required when generating `.mli` files.

## `%type<type> S1 S2 S3`

This declaration can be used to declare the types of non-terminals outside the `%start` declaration. Currently, `%type` declarations for non-starting symbols are ignored. Generally, `%start<type> symbol` is equivalent to `%type<type> symbol %start symbol`.

## `%left S1 S2 S3`, `%right S1 S2 S3`, `%nonassoc S1 S2 S3`

These declarations are used to define precedence levels for operators. While the names of precedence levels typically correspond to terminal names, they can be arbitrary. Importantly, these are the only declarations whose relative order matters.

See [Precedence Declarations](#precedence-declarations) for more information.

## Example

Below is an example `.mly` file that demonstrates the usage of various declaration types:

```mly
%{
  let rec pow b = function
    | 0 -> 1
    | 1 -> b
    | e -> b * pow b (e - 1)
%}

%token<int> NUMBER
%token PLUS MINUS TIMES DIVIDE POWER

%start<int> main

%type<int> expr term factor

%left PLUS MINUS
%left TIMES DIVIDE
%right POWER
%nonassoc uminus

%%
```

# Rule Definitions

## Precedence Declarations

TODO

## Parametric Rules

TODO

## Inline Rules

TODO

## Anonymous Rules

TODO

## Higher-order Parameters

TODO

## Conditional Semantic Actions

TODO

## Standard Library

All of Menhir's standard library is implemented in `cpspg`. See [Standard.mly](https://github.com/fram-lang/cpspg/blob/main/lib/Standard.mly) for the implementation.

# `ocamlyacc` Compatibility

For compatibility with `ocamlyacc`, the following can also be used:
- C-style comments `// ...` and `/* ... */`
- `%0` or `%term` instead of `%token`
- `%<` instead of `%left`
- `%>` instead of `%right`
- `%2` or `%binary` instead of `%nonassoc`
- `%\` instead of `%%`

All of the above are highly discouraged.
