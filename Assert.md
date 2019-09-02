_Zoroaster_ comes with an assertion library `@zoroaster/assert` that exports the following methods to be used for assertions in tests:

- <kbd>equal</kbd> which is `require('assert').equal` for equality assertions on primitives such as strings.
- <kbd>ok</kbd> which is `require('assert').ok` for truthy assertions.
- <kbd>deepEqual</kbd> which is an alias for `@zoroaster/deep-equal` for assertions of complex objects, with red/green difference highlighting. It runs `assert.strictEqual` first and then uses an algorithm to show the differences in color.
- <kbd>throws</kbd> which is an alias for `assert-throws` for assertions on the presence of errors in synchronous and asynchronous function calls.
- <kbd>assert</kbd> which is just `require('assert').equal`.

```js
import { equal, ok, deepEqual, throws, assert } from 'zoroaster'
```

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## throws

The [`assert-throws`][1] library is the easiest way to test whether an asynchronous function throws expected errors.

```js
import { throws } from '@zoroaster/assert'

{
  async 'throws an error when choosing an unknown side'() {
    const zoroaster = new Zoroaster()
    await throws({
      async fn() {
        await zoroaster.side(Zoroaster.MAGI),  // follow yet unknown way
      },
      message: 'Unknown side',
    })
  },
}
```

See [`assert-throws` API documentation][1] to learn more about assertions.

[1]: https://npmjs.org/package/assert-throws
