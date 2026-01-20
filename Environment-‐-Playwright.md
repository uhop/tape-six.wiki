This environment is based on [Environment - browsers](./Environment-‐-Browsers). Read it first to learn how to run a server and write tests.

# Playwright

[Playwright](https://npmjs.com/package/playwright) is a browser automation library. It can run individual tests in a browser using
a command-line interface. If you want to use it, you need to install Playwright.

Example of a Playwright script for the test shown in [Environment - browsers](./Environment-‐-Browsers)
(it assumes that the server is running at `http://localhost:3000`):

```js
import process from 'node:process';
import {chromium} from 'playwright';

const main = async () => {
  const browser = await chromium.launch({headless: true, args: ['--no-sandbox']});
  const page = await browser.newPage();

  page.on('console', msg =>
    console[typeof console[msg.type()] == 'function' ? msg.type() : 'log'](msg.text())
  );
  page.on('pageerror', e => console.error(e));

  await page.exposeFunction('__tape6_reportResults', async text => {
    await browser.close();
    switch (text) {
      case 'success':
        process.exit(0);
        break;
      case 'failure':
        process.exit(1);
        break;
    }
  });

  await page.goto('http://localhost:3000/tests/web/test-simple.html?flags=M');
};

main().then(
  () => console.log('Done.'),
  error => console.error('ERROR:', error)
);
```

It can be found in the [tests/playwright-chrome.js](https://github.com/uhop/tape-six/blob/master/tests/playwright-chrome.js) file.

Running the above script with Node will produce results in the console:

```bash
node tests/playwright-chrome.js
```
