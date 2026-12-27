# Linear links

An extension of Office: links to Linear issues show their title, state and person. One file, `extension.json`: no code, no service. Office keeps the sign-ins and makes the calls.

It takes over what Office read by itself: the sign-ins people gave, the lists on pages and the links go on.

| File | Holds |
| --- | --- |
| `extension.json` | Which links are Linear's, what Office asks Linear, and where each word is in the answer |
| `test/answers/` | Answers in the form of [Linear's API](https://linear.app/developers/graphql) |
| `test/links.test.mjs` | The links people paste, and what those answers give |

To use it, read [docs/use-it.md](docs/use-it.md).

## Work on it

1. Run `npm install`, then `npm test`.
   Check: the tests pass, and it ends with `0 problems`.
2. Run `npm run dev`, give the address of a test organization where you signed in to Linear, and select **Allow** in the browser.
   Check: a link to an issue shows its title. Ctrl+C removes it, and Office reads the links by itself again.

> Note: it needs `office-ext` 0.2.1 or later, for `takesOver`.

## Release a version

1. Raise `version` in `extension.json` and `package.json`.
2. Push. Check: **test** is green under **Actions**.
3. Run `npm run submit -- --office <the address of your Office>`, with the provider's key in `OFFICE_PROVIDER_KEY`.
   Check: it prints `Submitted:`, and the address where you follow it.

## License

AGPLv3: see [LICENSE](LICENSE). Copyright (C) 2026 CTO UP.
