
## First off

I have every intention of maintaining and improving the browser support for Toffee, but no one has really told me they're using it yet.  So please let me know (a) if you are, and (b) what additions you'd like.

## The basic idea

The `toffee` command-line program compiles your .toffee templates into a .js file, which you can include in your website.

## Installing

To install the `toffee` program, use `npm`, which comes with NodeJs:

```bash
npm install -g toffee
```

Throw a `sudo` in there, if you like to do things as root.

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

### Rendering separate `.js` files for each `.toffee` file

I will add support for this as soon as someone asks for it. However, there are certain disadvantages to this method, so I don't use it:

* Disadvantage #1: all the JS files will need some overhead JS (definition of partial, escape functions, etc.), or you'll have to include a secondary `toffee.js` file that defines them. This just seems like extra junk.
* Disadvantage #2: in the call the compiler you'll have to explain what the base path is of all your templates, so the templates can include each other. (e.g., when one template tries to include '../foo/bar.toffee')
* Disadvantage #3: It's more work for you, since you'll need to selectively include template files around your site.

For these reasons, I haven't bothered with it yet, but it's not a terrible addition.


