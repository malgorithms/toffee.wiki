
`toffee` is a command-line program that compiles your .toffee templates into .js files you can use in the browser. For your convenience, there are a variety of ways you can compile. For example, an entire project can be compiled into a single `.js` file, or directories or templates can be compiled into separate files.  Further, even if templates are provided in separate .js files, they may use each other via the `partial` command, so long as both .js files are included in the page.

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

```bash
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

### Compiling as separate .js files

If you call `toffee` with -d <dirname>, it will compile your input file(s) into individual .js files, mirroring the directory structure of the input. See:

```bash
> toffee some_dir -d output_templates
```

This works identically to the standalone example, above, except that you selectively can include the templates you want. For example, here's how you'd use that output.

```html
<script src="output_templates/bleah/foo.js"></script>
<script src="output_templates/bleah/bar.js"></script>
<script>
  var output1 = toffee.templates["/bleah/foo.toffee"].pub(some_vars1);
  var output2 = toffee.templates["/bleah/bar.toffee"].pub(some_vars2);
  doSomethingWith(output1, output2);
</script>
```


### Minimizing output (a smaller JS file)

If called with `-m`, Toffee will minimize the output JavaScript by a considerable amount. This is turned off by default to make any runtime bugs in your CoffeeScript easier to debug.

```
> toffee -m some_dir -o minimized_templates.js
```

### Piping to stdout instead of an output file

If called with `-p`, Toffee will print its output. `-p` and `-o` can be used together, if you want.

### Rendering separate `.js` files for each `.toffee` file

I will add support for this as soon as someone asks for it. However, there are certain disadvantages to this method, so I don't use it:

* Disadvantage #1: all the JS files will need some overhead JS (definition of partial, escape functions, etc.), or you'll have to include a secondary `toffee.js` file that defines them. Both solutions are kind of annoying.
* Disadvantage #2: in the call the compiler you'll have to pass the base path of all your templates, so the templates can include each other with relative paths. (e.g., `partial '../foo.toffee'` needs to mean something.)
* Disadvantage #3: It's more work for you, since you'll need to include template files selectively where needed.

For these reasons, I haven't bothered with it yet, but if you have hundreds of template files, you might want this to avoid a large consolidated file. In that case, let me know.