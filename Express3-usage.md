## Prerequisite

If you haven't yet, install the `toffee` module:

```bash
> npm install -g toffee
```

In Express 3.x to make it your default engine:

```
app.set 'view engine', 'toffee'
```

In Express 3.x to use it just for .toffee files:

```
toffee = require 'toffee'
app.engine 'toffee', toffee.__express
```




## See Also

 * [Wiki Home](https://github.com/malgorithms/toffee/wiki/Home)
 * [Readme.md](https://github.com/malgorithms/toffee/blob/master/README.md)