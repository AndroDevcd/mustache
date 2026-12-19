# mustache

Mustache templates for [Sharp](https://github.com/AndroDevcd/Sharp): logic-less text with `{{name}}`, sections,
inverted sections, partials, comments, set delimiters and lambdas, rendered from a `json_value`, a dictionary, a list
or an object of a class. A port of [mustache.js](https://github.com/janl/mustache.js) (MIT), written entirely in
Sharp; the [Mustache specification](https://github.com/mustache/spec) is its test suite and passes in full.

## Install

```
hone install github.com/androdevcd/mustache
```

```
import ( mustache )
```

(`std.data` is imported as usual for `json_value`.) Needs Sharp 0.8.0 or newer.

## Use

```
import ( std.io, std.data, std.json, mustache )

@json
class invoice {
    customer : string = "";
    total : double = 0;
    lines : list<string> = new list<string>();
}

def main() {
    // a json_value
    data := json.parse(`{"name": "Ada", "items": [{"n": "tea"}, {"n": "cake"}], "vip": true}`);
    println(mustache.render("Hello {{name}}!{{#vip}} *{{/vip}}\n{{#items}}- {{n}}\n{{/items}}", data));

    // a dictionary
    println(mustache.render("{{greeting}}, {{who}}", { "greeting": "Hi", "who": "<world>" }));

    // a @json class
    bill := new invoice();
    bill.customer = "Ada";
    bill.total = 12.5;
    bill.lines.add("tea");
    bill.lines.add("cake");
    println(mustache.render("{{customer}} owes {{total}} for {{#lines}}{{.}} {{/lines}}", bill));

    // compiled once, partials by name
    t := mustache.compile("<ul>\n{{#items}}\n  {{> item}}\n{{/items}}\n</ul>\n");
    t.partial("item", "<li>{{n}}</li>\n");
    print(t.render(data));

    // a block that sets the template up
    page := mustache.render("{{> head}}{{#items}}{{> row}}{{/items}}", data) {
        partial("head", "items: ");
        partial("row", "[{{n}}]");
        escape { text -> return text; };
    };
    println(page);

    // lambdas live in a dictionary
    view := new dictionary<string, object>();
    view["name"] = "Ada";
    view["bold"] = mustache.lambda { text -> return "<b>" + text + "</b>"; };
    view["today"] = mustache.lambda { -> return "2026-12-13"; };
    println(mustache.render("{{#bold}}{{name}}{{/bold}} on {{today}}", view));

    // other delimiters, and an error
    println(mustache.compile("Hello <% name %>", "<%", "%>").render(data));
    try {
        mustache.compile("{{#open}} never closed");
    } catch(e: mustache_exception) {
        println(e.get_message());
    }
}
```

```
Hello Ada! *
- tea
- cake

Hi, &lt;world&gt;
Ada owes 12.5 for tea cake 
<ul>
  <li>tea</li>
  <li>cake</li>
</ul>
items: [tea][cake]
<b>Ada</b> on 2026-12-13
Hello Ada
mustache: unclosed section "open" at 22
```

The whole API:

| | |
|---|---|
| `mustache.render(template, data)` | the text; `data` is a `json_value`, a dictionary, a list, an object of a class, or null |
| `mustache.render(template, data) { partial(...); escape { } }` | the same, after the block set the template up |
| `t := mustache.compile(template)` | parsed once; `compile(template, "<%", "%>")` for other delimiters from the start |
| `t.partial(name, text)` | the partial `{{> name}}` renders; returns `t`, so calls chain |
| `t.escape { text -> ... }` | another escaper for `{{name}}` (HTML by default); returns `t` |
| `t.render(data)` | the text |
| `mustache.lambda { -> ... }`, `mustache.lambda { text -> ... }` | a lambda to put in a dictionary, for `{{name}}` and for `{{#name}}...{{/name}}` |
| `mustache.escape_html(text)` | the default escaping: `& < > " ' / ` =` become entities |

**The data.** A `json_value` is used as it is. A dictionary gives its entries by name (any key and value types;
numbers in a `dictionary<string, object>` are `new int_ref(3)`, `new double_ref(1.5)`, `new bool_ref(true)`). A list or an
array is a list. A class with `@json` is asked for its `to_json_value()` (so `@key` names apply); any other class
gives its fields by name. A name that is not in the data renders nothing, and nothing is an error at render time:
a template that is not valid Mustache throws `mustache_exception` (a `parse_exception`, with the byte position)
when it is compiled.

**What a value does.** False in a section: null, `false`, `0`, NaN, an empty text; an empty list renders a section
zero times and an inverted section once. `{{name}}` writes a number without trailing zeros (`1.21`, `85`), a
boolean as `true` / `false`, a list as its items with commas between, an object as its JSON. `{{items.0}}` is the
first item of a list. A lambda is called for `{{name}}` with no text and for `{{#name}}` with the raw text of the
section; what it returns is rendered as a template (the specification's `~lambdas` module), and a lambda is
truthy in `{{^name}}`.

**Lines.** A line with only a section, inverted section, comment, partial or set-delimiter tag on it (and
whitespace) disappears whole, line end included; a standalone partial's indentation goes in front of every line of
the partial. A partial is parsed with the delimiters the template was compiled with, not with ones set inside it.

## Tests

```
sharpc -P <this folder> -tests -run
```

30 tests in the groups `mustache.spec` (one test per file of the specification, every case of the file; 146 cases
over comments, delimiters, interpolation, inverted, partials, sections and `~lambdas`, all passing) and
`mustache.api` (the kinds of data, lambdas, compiled templates, the setup block, errors). The specification's
files are carried in `tests/data/`.

## What is not here

- The optional modules `~inheritance` (`{{<parent}}`, `{{$block}}`) and `~dynamic-names` (`{{>*name}}`) of the
  specification. `{{$name}}` and `{{<parent}}` are looked up as variables called `$name` and `<parent`, and
  `{{>*name}}` is a partial called `*name`: they render nothing unless the data has such names.
- mustache.js's own treatment of a function in the data (called at lookup time, a returned function as a
  higher-order section with `(text, render)`). Lambdas here follow the specification and are `mustache.lambda`
  objects, because a Sharp closure stored as an `object` cannot be recognised and called again.
- Partials given as a loader function, the token arrays of `Mustache.parse`, the template cache and the global
  `Mustache.tags` / `Mustache.escape` settings: a template has its own partials, delimiters and escaper.
- JavaScript's properties of primitives in dotted names (`{{name.length}}`), and Unicode whitespace around tag
  names: whitespace inside a tag is ASCII (space, tab, line ends, form feed, vertical tab).
- Two places where mustache.js and the specification disagree go the specification's way: `{{#a}}{{b.c}}{{/a}}`
  does not look for `b.c` outside `a` once `a` has a `b` ("Dotted Names - Context Precedence"), and an object
  interpolated is its JSON, not `[object Object]`.

## License

Apache 2.0, see LICENSE. The parsing and rendering rules are mustache.js's, Copyright (c) 2009 Chris Wanstrath,
2010-2014 Jan Lehnardt, 2010-2015 the mustache.js community, MIT License; the test data in `tests/data/` is the
Mustache specification, Copyright (c) 2010-2022 Mustache Contributors, MIT License. Both notices are in NOTICE and
`tests/data/LICENSE`.
