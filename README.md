# webmate TypeScript and JavaScript SDK Samples <img src="https://avatars.githubusercontent.com/u/13346605" alt="webmate logo" width="28"/>

This repository contains examples of how to use the official [webmate TypeScript and JavaScript SDK](https://github.com/webmate-io/webmate-sdk-js).


## Setup

Use Node.js 20 or later. From the repository root, install the locked dependencies.

```bash
npm ci
```

The live samples use the API key, project ID, and endpoints configured in
[`src/credentials.ts`](src/credentials.ts). Set the credentials in your local
checkout before running the live tests.

Run `npm run build` to compile the TypeScript examples from `src/` to `test/`.
This build works with the placeholder credentials.

## Samples

`npm test` builds the examples and runs the Mocha, Cucumber, and Protractor
suites against your webmate project. To run a specific suite, use the commands
below from the repository root.

| Sample | Frameworks | Command |
| --- | --- | --- |
| [Cucumber page example](src/cucumber/example-page.steps.ts) | Cucumber, WebdriverIO, Chai | `npm run cucumber-test` |
| [Device interaction](src/device-interaction.test.ts) | Mocha, Chai | `npm run build && npm exec -- mocha --grep "Device Interaction Test"` |
| [Selenium](src/selenium-test.test.ts) | WebdriverIO, Mocha, Chai | `npm run selenium-test` |
| [URL-based cross-browser test](src/url-based-crossbrowser-test.test.ts) | Mocha, Chai | `npm run cb-test` |
| [Legacy Protractor example](src/protractor/example-page-spec.ts) | Protractor, Jasmine | `npm run protractor-test` |

The [Protractor project](https://github.com/angular/protractor) is archived.
The legacy example's browser settings are in
[`src/protractor/conf.ts`](src/protractor/conf.ts).


## webmate API

Although, the SDK provides a number of features and convenience wrappers it doesn't exhaust the full potential of the webmate API.
See the REST API [Swagger documentation](https://app.webmate.io/swagger) for a comprehensive summary of the webmate functionalities.
