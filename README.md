# JWTIn

Simple service-to-service authentication with JSON Web Tokens, using shared secrets from an environment variable.

Each pair of services signs and checks tokens with both of their secrets combined.

## Quick start

Not published on npm. Clone it and run the tests:

```bash
git clone https://github.com/alialfredji/jwtin.git
cd jwtin
yarn install
yarn test
```

## Define Services Secrets

You need to provide an environment variable `JWTIN` with a JSON encoded map of `service:secret`:

```bash
JWTIN="{\"s1\":\"aaa\", \"s2\":\"bbb\"}"
```

## Create a Token

```js
const { createToken } = require('./index')
const token = await createToken('s1', 's2', { foo: 123 })
```

The token's secret will be `secret(s1) + secret(s2)`

## Validate a Token

```js
const { validateToken } = require('./index')
const token = await validateToken('xxx')
// console.log(token.from)
// console.log(token.to)
// console.log(token.payload)
```

Status: experiment, not maintained.
