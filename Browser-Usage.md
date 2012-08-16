## First off

I have every intention of maintaining and improving the browser support for Toffee, but no one has told me they're using it in the browser yet.  So please let me know (a) if you are, and (b) what additions you'd like.

## The basic idea

The `toffee` command-line program compiles your .toffee templates into a .js file.

## Prerequisite

If you haven't yet, install the `toffee` program:

```bash
npm install -g toffee
```

### Getting help

At any time, this will get you basic help:
```
toffee --help
```

### The simplest example

```
toffee <some_dir> -o my_templates.js
```

This recursively hunts for all `.toffee` files in _some_dir_, compiles all of them into JS, includes a certain amount of overhead (defining toffee's escape functions, partial function, etc.), and dumps the output into _my_templates.js_

Now, let's say you have a template, _foo.toffee_, which sits in `<some_dir>/bleah/foo.toffee.` Using it is easy:

```html
<script src="my_templates.js"></script>
<script>
  var some_vars = /* whatever */ ;
  var output = toffee.templates["/bleah/foo.toffee"].pub(some_vars);
  doSomethingWith(output);
</script>
```

Note how templates are accessed relative to the base (compilation root) path? This is important, as it's what allows partials to work. If `/foo/bar/car.toffee` calls `partial "../roar.toffee"`, the toffee library will know this refers to `toffee.templates["/foo/roar.toffee"]`. 

In other words, partials work the same server-side and in the browser.

### Rendering separate `.js` files for each `.toffee` file

I will add support for this as soon as someone asks for it. However, there are certain disadvantages to this method, so I don't use it:

* Disadvantage #1: all the JS files will need some overhead JS (definition of partial, escape functions, etc.), or you'll have to include a secondary `toffee.js` file that defines them. Both solutions are kind of annoying.
* Disadvantage #2: in the call the compiler you'll have to pass the base path of all your templates, so the templates can include each other with relative paths. (e.g., `partial '../foo.toffee'` needs to mean something.)
* Disadvantage #3: It's more work for you, since you'll need to include template files selectively where needed.

For these reasons, I haven't bothered with it yet, but if you have hundreds of template files, you might want this to avoid a large consolidated file. In that case, let me know.
