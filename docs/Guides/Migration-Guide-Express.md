# Migration Guide: Express to Fastify

This guide provides a practical reference for migrating an existing
Express application to Fastify. Each section compares a common Express
pattern with its Fastify equivalent, accompanied by code examples.

Fastify is designed for high performance and a great developer
experience. Its plugin architecture, built-in validation, and
structured lifecycle hooks offer significant advantages over the
middleware-centric approach of Express.

## Table of Contents

- [Application Setup](#application-setup)
- [Routing](#routing)
  - [Basic Routes](#basic-routes)
  - [Route Parameters](#route-parameters)
  - [Route Prefixing and Grouping](#route-prefixing-and-grouping)
- [Request and Reply](#request-and-reply)
  - [Accessing Request Data](#accessing-request-data)
  - [Sending Responses](#sending-responses)
  - [Setting Status Codes and Headers](#setting-status-codes-and-headers)
  - [Redirects](#redirects)
- [Middleware to Hooks and Plugins](#middleware-to-hooks-and-plugins)
  - [Application-Level Middleware](#application-level-middleware)
  - [Route-Level Middleware](#route-level-middleware)
  - [Using Existing Express Middleware](#using-existing-express-middleware)
- [Error Handling](#error-handling)
- [Validation and Serialization](#validation-and-serialization)
- [Serving Static Files](#serving-static-files)
- [Template Rendering](#template-rendering)
- [Parsing Request Bodies](#parsing-request-bodies)
- [Logging](#logging)
- [Decorators: Extending Request and Reply](#decorators-extending-request-and-reply)
- [Testing](#testing)
- [Plugin Equivalents](#plugin-equivalents)

## Application Setup

**Express:**

```js
const express = require('express')
const app = express()

app.listen(3000, () => {
  console.log('Server listening on port 3000')
})
```

**Fastify:**

```js
const fastify = require('fastify')({ logger: true })

fastify.listen({ port: 3000 }, (err, address) => {
  if (err) {
    fastify.log.error(err)
    process.exit(1)
  }
})
```

With `async/await`:

```js
const fastify = require('fastify')({ logger: true })

const start = async () => {
  try {
    await fastify.listen({ port: 3000 })
  } catch (err) {
    fastify.log.error(err)
    process.exit(1)
  }
}
start()
```

Key differences:
- Fastify has built-in logging via
  [Pino](https://github.com/pinojs/pino). Enable it by passing
  `{ logger: true }` when creating the instance.
- The `listen` method accepts an options object instead of positional
  arguments.
- Fastify natively supports `async/await` across its entire API.

## Routing

### Basic Routes

**Express:**

```js
app.get('/', (req, res) => {
  res.json({ hello: 'world' })
})

app.post('/users', (req, res) => {
  res.status(201).json({ id: 1, name: req.body.name })
})
```

**Fastify:**

```js
fastify.get('/', async (request, reply) => {
  return { hello: 'world' }
})

fastify.post('/users', async (request, reply) => {
  reply.code(201)
  return { id: 1, name: request.body.name }
})
```

Key differences:
- In Fastify, returning a value from an `async` handler
  automatically serializes and sends the response. There is no need
  to call `reply.send()` explicitly when using `async` handlers.
- Objects returned from handlers are serialized as JSON by default.
- Use `reply.code()` instead of `res.status()` to set the HTTP
  status code.

### Route Parameters

**Express:**

```js
app.get('/users/:id', (req, res) => {
  res.json({ userId: req.params.id })
})
```

**Fastify:**

```js
fastify.get('/users/:id', async (request, reply) => {
  return { userId: request.params.id }
})
```

Route parameters work the same way. The main difference is that
Fastify uses `request` instead of `req` by convention, and
`request.params` can be validated with a JSON Schema (see
[Validation and Serialization](#validation-and-serialization)).

### Route Prefixing and Grouping

In Express, `express.Router()` is used to group routes under a
common prefix. In Fastify, use the
[plugin system](../Reference/Plugins.md) with a `prefix` option.

**Express:**

```js
const router = express.Router()

router.get('/profile', (req, res) => {
  res.json({ name: 'Alice' })
})

router.get('/settings', (req, res) => {
  res.json({ theme: 'dark' })
})

app.use('/user', router)
```

**Fastify:**

```js
async function userRoutes(fastify, options) {
  fastify.get('/profile', async (request, reply) => {
    return { name: 'Alice' }
  })

  fastify.get('/settings', async (request, reply) => {
    return { theme: 'dark' }
  })
}

fastify.register(userRoutes, { prefix: '/user' })
```

Each registered plugin creates an
[encapsulation context](../Reference/Encapsulation.md). Decorators
and hooks registered inside the plugin are scoped to that context
and its children, preventing unintended side effects.

## Request and Reply

### Accessing Request Data

| Express          | Fastify             |
| ---------------- | ------------------- |
| `req.query`      | `request.query`     |
| `req.params`     | `request.params`    |
| `req.body`       | `request.body`      |
| `req.headers`    | `request.headers`   |
| `req.ip`         | `request.ip`        |
| `req.hostname`   | `request.hostname`  |
| `req.protocol`   | `request.protocol`  |
| `req.method`     | `request.method`    |
| `req.url`        | `request.url`       |

Access the underlying Node.js request object via `request.raw`
(equivalent to Express's `req` itself).

### Sending Responses

**Express:**

```js
res.json({ data: 'value' })
res.send('plain text')
res.send(Buffer.from('binary'))
```

**Fastify:**

```js
// JSON (automatic when returning an object)
return { data: 'value' }

// Plain text
reply.type('text/plain')
return 'plain text'

// Buffer
return Buffer.from('binary')
```

In Fastify, the `Content-Type` header is set automatically based on
the type of the payload. Objects are serialized as JSON,
strings are sent as `text/plain`, and buffers are sent as
`application/octet-stream`. Override the content type with
`reply.type()`.

### Setting Status Codes and Headers

**Express:**

```js
res.status(201).set('X-Custom', 'value').json({ created: true })
```

**Fastify:**

```js
reply.code(201).header('X-Custom', 'value')
return { created: true }
```

| Express               | Fastify                    |
| --------------------- | -------------------------- |
| `res.status(code)`    | `reply.code(code)`         |
| `res.set(key, value)` | `reply.header(key, value)` |
| `res.get(key)`        | `reply.getHeader(key)`     |
| `res.type(type)`      | `reply.type(type)`         |

### Redirects

**Express:**

```js
res.redirect('/new-location')
res.redirect(301, '/permanent')
```

**Fastify:**

```js
reply.redirect('/new-location')
reply.redirect('/permanent', 301)
```

Note: In Fastify, the status code is the second argument to
`redirect`, not the first.

## Middleware to Hooks and Plugins

Express relies on middleware functions for cross-cutting concerns.
Fastify replaces this pattern with
[lifecycle hooks](../Reference/Hooks.md) and
[plugins](../Reference/Plugins.md).

### Application-Level Middleware

**Express:**

```js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`)
  next()
})
```

**Fastify (using a hook):**

```js
fastify.addHook('onRequest', async (request, reply) => {
  request.log.info(`${request.method} ${request.url}`)
})
```

Fastify provides several hooks at different stages of the request
lifecycle:

| Hook               | Equivalent Express Phase         |
| ------------------ | -------------------------------- |
| `onRequest`        | Before route handler (earliest)  |
| `preParsing`       | Before body parsing              |
| `preValidation`    | Before schema validation         |
| `preHandler`       | After validation, before handler |
| `preSerialization` | Before response serialization    |
| `onSend`          | Before response is sent          |
| `onResponse`       | After response is sent           |
| `onError`          | When an error occurs             |

This structured lifecycle provides finer control than the linear
middleware chain in Express. See the
[Lifecycle](../Reference/Lifecycle.md) documentation for a
complete overview.

### Route-Level Middleware

**Express:**

```js
function authenticate(req, res, next) {
  if (!req.headers.authorization) {
    return res.status(401).json({ error: 'Unauthorized' })
  }
  next()
}

app.get('/protected', authenticate, (req, res) => {
  res.json({ secret: 'data' })
})
```

**Fastify (using a route-level hook):**

```js
async function authenticate(request, reply) {
  if (!request.headers.authorization) {
    reply.code(401)
    throw new Error('Unauthorized')
  }
}

fastify.get('/protected', {
  preHandler: authenticate
}, async (request, reply) => {
  return { secret: 'data' }
})
```

Route-level hooks attach directly to specific routes. They
can also be arrays for chaining multiple functions.

### Using Existing Express Middleware

To ease the transition, Fastify supports existing Express middleware
through
[`@fastify/express`](https://github.com/fastify/fastify-express) or
[`@fastify/middie`](https://github.com/fastify/middie).

```js
await fastify.register(require('@fastify/express'))
fastify.use(require('cors')())
fastify.use(require('helmet')())
```

This approach works as a bridge during migration. Replace Express
middleware with native Fastify plugins over time for the best
performance.

## Error Handling

**Express:**

```js
app.use((err, req, res, next) => {
  console.error(err.stack)
  res.status(500).json({ error: 'Internal Server Error' })
})
```

**Fastify:**

```js
fastify.setErrorHandler((error, request, reply) => {
  request.log.error(error)
  reply.code(error.statusCode || 500)
  return { error: error.message }
})
```

Key differences:
- Fastify uses a dedicated `setErrorHandler` method instead of a
  four-argument middleware function.
- In `async` handlers, throw an error to trigger the error handler.
  There is no need to call `next(err)`.
- Fastify errors can include a `statusCode` property that is
  respected automatically.
- The error handler can be scoped to specific plugins using
  [encapsulation](../Reference/Encapsulation.md).

To set a custom 404 handler:

**Express:**

```js
app.use((req, res) => {
  res.status(404).json({ error: 'Not Found' })
})
```

**Fastify:**

```js
fastify.setNotFoundHandler((request, reply) => {
  reply.code(404)
  return { error: 'Not Found' }
})
```

## Validation and Serialization

One of Fastify's most powerful features is built-in request
validation and response serialization using JSON Schema.

**Express (with manual validation):**

```js
app.post('/users', (req, res) => {
  if (!req.body.name || typeof req.body.name !== 'string') {
    return res.status(400).json({ error: 'Invalid name' })
  }
  if (!req.body.age || typeof req.body.age !== 'number') {
    return res.status(400).json({ error: 'Invalid age' })
  }
  res.status(201).json({ id: 1, name: req.body.name, age: req.body.age })
})
```

**Fastify (with JSON Schema):**

```js
fastify.post('/users', {
  schema: {
    body: {
      type: 'object',
      required: ['name', 'age'],
      properties: {
        name: { type: 'string' },
        age: { type: 'integer', minimum: 0 }
      }
    },
    response: {
      201: {
        type: 'object',
        properties: {
          id: { type: 'integer' },
          name: { type: 'string' },
          age: { type: 'integer' }
        }
      }
    }
  }
}, async (request, reply) => {
  reply.code(201)
  return { id: 1, name: request.body.name, age: request.body.age }
})
```

Advantages of schema-based validation:
- Automatic 400 responses for invalid requests with detailed error
  messages.
- Response serialization provides a 10-20% throughput improvement.
- Schemas serve as self-documenting API contracts.
- Use `addSchema` to share schemas across routes.

See the [Validation and Serialization](../Reference/Validation-and-Serialization.md)
documentation for the complete reference.

## Serving Static Files

**Express:**

```js
const path = require('node:path')
app.use('/public', express.static(path.join(__dirname, 'public')))
```

**Fastify:**

```js
const path = require('node:path')

fastify.register(require('@fastify/static'), {
  root: path.join(__dirname, 'public'),
  prefix: '/public/'
})
```

Install with `npm i @fastify/static`. See
[@fastify/static](https://github.com/fastify/fastify-static) for
all available options.

## Template Rendering

**Express:**

```js
app.set('view engine', 'ejs')
app.set('views', './views')

app.get('/', (req, res) => {
  res.render('index', { title: 'Home' })
})
```

**Fastify:**

```js
fastify.register(require('@fastify/view'), {
  engine: { ejs: require('ejs') },
  root: './views'
})

fastify.get('/', async (request, reply) => {
  return reply.view('index.ejs', { title: 'Home' })
})
```

Install with `npm i @fastify/view`. See
[@fastify/view](https://github.com/fastify/point-of-view) for
supported template engines and configuration.

## Parsing Request Bodies

Express requires `express.json()` and `express.urlencoded()`
middleware to parse request bodies. Fastify parses JSON and plain
text request bodies out of the box.

**Express:**

```js
app.use(express.json())
app.use(express.urlencoded({ extended: true }))
```

**Fastify:**

```js
// JSON and text/plain parsing are built-in.
// No additional setup is needed.

// To add a custom content type parser:
fastify.addContentTypeParser(
  'application/x-www-form-urlencoded',
  { parseAs: 'string' },
  (req, body, done) => {
    const parsed = new URLSearchParams(body)
    done(null, Object.fromEntries(parsed))
  }
)
```

To handle `application/x-www-form-urlencoded` as Express does,
use
[@fastify/formbody](https://github.com/fastify/fastify-formbody):

```js
fastify.register(require('@fastify/formbody'))
```

See the
[Content-Type Parser](../Reference/ContentTypeParser.md)
documentation for details.

## Logging

Express does not include a logger. Most projects use a third-party
library such as `morgan` or `winston`. Fastify includes
[Pino](https://github.com/pinojs/pino) as a built-in logger.

**Express (with morgan):**

```js
const morgan = require('morgan')
app.use(morgan('combined'))

app.get('/', (req, res) => {
  console.log('Processing request')
  res.json({ hello: 'world' })
})
```

**Fastify:**

```js
// Enable logging when creating the instance
const fastify = require('fastify')({ logger: true })

fastify.get('/', async (request, reply) => {
  request.log.info('Processing request')
  return { hello: 'world' }
})
```

Each request has a dedicated `request.log` child logger with a
unique request ID. Outside of request handlers, use
`fastify.log`. See the [Logging](../Reference/Logging.md)
documentation for advanced configuration.

## Decorators: Extending Request and Reply

In Express, extending `req` or `res` is done by attaching
properties in middleware. Fastify provides a formal
[Decorator API](../Reference/Decorators.md) that preserves
JavaScript engine optimizations.

**Express:**

```js
app.use((req, res, next) => {
  req.startTime = Date.now()
  next()
})

app.get('/', (req, res) => {
  const elapsed = Date.now() - req.startTime
  res.json({ elapsed })
})
```

**Fastify:**

```js
fastify.decorateRequest('startTime', 0)

fastify.addHook('onRequest', async (request, reply) => {
  request.startTime = Date.now()
})

fastify.get('/', async (request, reply) => {
  const elapsed = Date.now() - request.startTime
  return { elapsed }
})
```

Declaring decorators with `decorateRequest` or `decorateReply`
before assigning values avoids hidden class transitions in the
JavaScript engine. Initialize the decorator with a value of the
same type as the eventual assignment (e.g., `0` for numbers,
`''` for strings, `null` for objects).

## Testing

Express testing typically requires starting the server or using
`supertest`. Fastify provides a built-in `inject` method for
lightweight testing without binding to a port.

**Express (with supertest):**

```js
const request = require('supertest')
const app = require('./app')

test('GET / returns hello', async () => {
  const res = await request(app).get('/')
  expect(res.statusCode).toBe(200)
  expect(res.body).toEqual({ hello: 'world' })
})
```

**Fastify (with inject):**

```js
const buildApp = require('./app')

test('GET / returns hello', async () => {
  const fastify = buildApp()

  const res = await fastify.inject({
    method: 'GET',
    url: '/'
  })

  expect(res.statusCode).toBe(200)
  expect(JSON.parse(res.payload)).toEqual({ hello: 'world' })
})
```

The `inject` method simulates an HTTP request without network
overhead, resulting in faster and more isolated tests. See the
[Testing](./Testing.md) guide for a complete walkthrough.

## Plugin Equivalents

This table maps commonly used Express middleware packages to their
Fastify equivalents:

| Express Package    | Fastify Plugin                                                                 |
| ------------------ | ------------------------------------------------------------------------------ |
| `cors`             | [`@fastify/cors`](https://github.com/fastify/fastify-cors)                    |
| `helmet`           | [`@fastify/helmet`](https://github.com/fastify/fastify-helmet)                |
| `serve-static`     | [`@fastify/static`](https://github.com/fastify/fastify-static)                |
| `express.json()`   | Built-in (no plugin needed)                                                    |
| `body-parser`      | Built-in (no plugin needed)                                                    |
| `cookie-parser`    | [`@fastify/cookie`](https://github.com/fastify/fastify-cookie)                |
| `express-session`  | [`@fastify/session`](https://github.com/fastify/session)                      |
| `multer`           | [`@fastify/multipart`](https://github.com/fastify/fastify-multipart)          |
| `compression`      | [`@fastify/compress`](https://github.com/fastify/fastify-compress)            |
| `express-rate-limit`| [`@fastify/rate-limit`](https://github.com/fastify/fastify-rate-limit)       |
| `passport`         | [`@fastify/passport`](https://github.com/fastify/fastify-passport)            |
| `express-ws`       | [`@fastify/websocket`](https://github.com/fastify/fastify-websocket)          |
| `csurf`            | [`@fastify/csrf-protection`](https://github.com/fastify/csrf-protection)      |
| `express-jwt`      | [`@fastify/jwt`](https://github.com/fastify/fastify-jwt)                      |
| `swagger-ui-express`| [`@fastify/swagger`](https://github.com/fastify/fastify-swagger)             |
| `morgan`           | Built-in ([Pino](https://github.com/pinojs/pino))                             |

For a comprehensive list of plugins, see the
[Ecosystem](./Ecosystem.md) guide.
