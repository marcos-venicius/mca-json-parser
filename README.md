# JSON library for [MCA language](https://github.com/marcos-venicius/MCA)

This is a very simple and small library and literally the first one of the language built outside of the standard library.

This library has two public functions:

- `loads(string) -> object` that accepts a json string and return a valid MCA object type
- `dumps(object) -> string` that accepts a valid MCA object type and return a json string

## How to use it

Since MCA doesn't have (and never will have) a package manager, the way we use external libraries is just like C: you get the file and paste it in your project.

So, just get this file [json.mca](./json.mca) and copy the contents of it and create a new `json.mca` file wherever you want in your project and import it like this:

```r
const json = import('./json.mca')

const settings = {
  'workspace': '~/projects/github/mca-json-parser',
  'author': 'johndoe@gmail.com\n "John Doe"',
  'roles': [
    {
      'name': 'lsp-enabled',
      'state': true
    },
    {
      'name': 'lint-enabled',
      'state': false
    }
  ],
  'github_key': ?,
  'version': {
    'major': 1,
    'minor': 5,
    'patch': 0,
    'as_number': 1.5
  },
  'location': {
    'lat': -3,
    'lng': -2
  }
}

const string = json.dumps(settings) # dump to a json string
const object = json.loads(string)   # transform the string into a valid MCA object
```

## Examples

You can also see usage examples [here](./examples).

We have a [basic](./examples/basic/main.mca) example and [a more complex one](./examples/real-world/main.mca).

> [!WARNING]
> This is not a 'production-ready' library. It just works for little stuff.
> It doesn't handle complex escaping sequences nor complex numbers like `1e-3` or some thing like that.