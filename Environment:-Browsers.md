# Running tests

`tape-six` tests can be run in a browser using a web server. A server can be something as `nginx` or `Apache`. Or you can use `tape6-server` to server a project's directory as a root. See other command-line environments on how to run it.

Example:

```bash
bun ./bin/tape6-server.js --trace
# or
tape6-server --trace
```

`tape6-server` will server a web application that executes tests and shows results. Just navigate to (typical location): http://localhost:3000/

# Individual tests

Individual tests can be run using a shim HTML and a web server (e.g., `tape6-server`).

Example of a shim located at [/tests/web/test-simple.html](https://github.com/uhop/tape-six/blob/master/tests/web/test-simple.html):

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Tape-six tests</title>
    <script type="module" src="../manual/test-three-tests.js"></script>
  </head>
  <body>
    <h1>Tape-six tests</h1>
    <p>See the console.</p>
  </body>
</html>
```

Results can be seen in the browser's console. If you used `localhost:3000` as a host, it can be reached at http://localhost:3000/tests/web/test-simple.html 
