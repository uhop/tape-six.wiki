<!-- markdownlint-disable single-title no-bare-urls -->
# Running tests

The `tape-six` tests can be run in a browser using a web server. A server can be something like `nginx` or `Apache`. Or you can use `tape6-server` to serve a project directory as root. See other command line environments for how to run the server.

Example:

```bash
node ./bin/tape6-server.js --trace
# or
tape6-server --trace
```

`tape6-server` will serve a web application that executes tests and shows results. Just navigate to (typical location): http://localhost:3000/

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

The results can be viewed in the browser console. If you used `localhost:3000` as the host, it can be reached at http://localhost:3000/tests/web/test-simple.html
