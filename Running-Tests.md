Mukurtu includes multiple types of test coverage: Unit testing, functional, (other types to be added, i.e. security, linting, performance, etc.)

## Running PHPUnit Tests

Mukurtu includes PHPUnit tests that leverage Drupal's built-in Kernel and Browser testing. The full list of tests executed in this way can be found within the `<testsuites>` section of the [`phpunit.xml`](https://github.com/MukurtuCMS/Mukurtu-CMS/blob/main/phpunit.xml) file.

Tests can be run with the following (from the project root):
```
# Copy the Mukurtu test suite PHPUnit configuration file to the root:
cp ./web/profiles/mukurtu/phpunit.ddev.xml ./phpunit.xml
# Run all tests:
ddev exec phpunit --verbose --testsuite kernel
```

## Running Playwright Tests

[Playwright](https://playwright.dev/) is used for browser-based testing. Playwright is JavaScript-based and executed via `npx` or `yarn`. For consistency with Playwright's documentation and simplifying the overall configuration, this document recommends installing `npm` and Playwright on the host machine (not within a DDEV docker container). Running directly on the host allows easier access to Playwright reports, the codegen tool, and running tests in browser (headed) mode.

### Install Node.js

If you don't yet have Node.js and npm, install via your preferred method. [NVM (Node Version Manager)](https://github.com/nvm-sh/nvm) is recommended if you have not yet installed Node.js.

If you're not sure if you have Node.js run:

```
which npm
```

Which should return something like `/home/[user]/.config/nvm/20.4.0/bin/npm`.

### Install Playwright

```
cd ./web/profiles/mukurtu/tests/playwright
npm install
npx playwright install
# Linux and Windows WSL2 only:
npx playwright install-deps
```

### Run tests

To run the entire test suite:

```
npx playwright test
```

Or to run an individual test:

```
npx playwright test tests/community.spec.ts
```

You can also run a test just to populate default content with:

```
npx playwright test tests/default-content.spec.ts
```

Note that tests run the default content test as a dependency before any other tests are run, so you can assume the default content exists rather than recreating it in every test case. If you want to delete the default content you can run:

```
npx playwright test tests/delete-default-content.spec.ts
```
