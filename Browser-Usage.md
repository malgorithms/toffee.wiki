## First off

I have every intention of maintaining and improving the browser support for Toffee, but no one has told me they're using it in the browser yet.  So please let me know (a) if you are, and (b) what additions you'd like.

## The basic idea

The `toffee` command-line program compiles your .toffee templates into a .js file.

## Prerequisite

If you haven't yet, install the `toffee` program:

```bash
> npm install -g toffee
```

### Getting help

At any time, this will get you basic help:
```
> toffee --help
```

### The simplest example

```
> toffee some_dir -o my_templates.js
```

This recursively hunts for all `.toffee` files in _some_dir_, compiling all of them into one beautiful _my_templates.js_ file. That file is a standalone engine. Including it in a page exposes all your templates.

Let's say you want to render `<some_dir>/bleah/foo.toffee.`

```html
<script src="my_templates.js"></script>
<script>
  var some_vars = /* whatever */ ;
  var output = toffee.templates["/bleah/foo.toffee"].pub(some_vars);
  doSomethingWith(output);
</script>
```

Note how templates are referred to relative to the base (compilation root) path. This is important, as it allows partials with relative paths to work.

Simply put, this way partials work the same server-side and in the browser.

### Minimizing output (a smaller JS file)

If called with `-m`, Toffee will minimize the output JavaScript by a considerable amount. This is turned off by default to make any runtime bugs in your CoffeeScript easier to debug.

```
> toffee -m some_dir -o minimized_templates.js
```

### Piping to stdout instead of an output file

If called with `-p`, Toffee will print its output. `-p` and `-o` can be used together, if you want.

### Outputting CoffeeScript instead of JavaScript

If called with `-c`, Toffee will output CoffeeScript instead of JavaScript. 

### Rendering separate `.js` files for each `.toffee` file

I will add support for this as soon as someone asks for it. However, there are certain disadvantages to this method, so I don't use it:

* Disadvantage #1: all the JS files will need some overhead JS (definition of partial, escape functions, etc.), or you'll have to include a secondary `toffee.js` file that defines them. Both solutions are kind of annoying.
* Disadvantage #2: in the call the compiler you'll have to pass the base path of all your templates, so the templates can include each other with relative paths. (e.g., `partial '../foo.toffee'` needs to mean something.)
* Disadvantage #3: It's more work for you, since you'll need to include template files selectively where needed.

For these reasons, I haven't bothered with it yet, but if you have hundreds of template files, you might want this to avoid a large consolidated file. In that case, let me know.
