I hate Husky, and you should too #shitlist

At its core, Husky is just a way to store [Git Hooks](https://git-scm.com/docs/githooks) in Git history. To achieve this, Husky makes you go through steps:

1. edit your `package.json`' `scripts.prepare` to add Husky
2. create hooks either by
   1. Storing them in a `.husky` folder
   2. Or in `husky.hooks` in your `package.json`

This is a lot just to run `npm test` now and then!

Husky has a bad history of design decisions. Before v5, installing Husky [required 47 packages](https://www.npmjs.com/package/husky/v/4.3.8)!!! Why does Husky need a whole ecosystem like `npx husky-init`? Overall Husky is a huge behemoth with a massive ecosystem that does nothing. It adds a lot of process that sounds fancy but does nothing. The package makes breaking changes all the time for nothing. It's a great example of the worst parts of JavaScript.

With so many recent frequent breaking changes. I've found that most repos with Husky are actually broken as maintainers have dutifully upgraded Husky without making the appropriate updates. Husky is not worth it! Throw it away!

## Alternatives

### Create your own hooks

I've been experimenting with this in my `package.json`:
```json
    "prepare": "echo 'npm run pre-commit' > .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit; echo 'npm run pre-push' > .git/hooks/pre-push && chmod +x .git/hooks/pre-push",
    "pre-commit": "lint-staged",
    "pre-push": "npm test"
```

Does it solve the 1000 use cases Husky solves? No. Does it make it easy to run npm scripts as git hooks? yes. It has 0 dependencies and shows exactly what it's doing without any abstractions.

### Old Husky

You can also use `npm install 'husky@<1'` to get [a good version of Husky](https://www.npmjs.com/package/husky/v/0.14.3).

### Other packages

There are also a lot of other Husky knock-offs:
* https://github.com/vercel/git-hooks
* Package agnostic: https://github.com/evilmartians/lefthook <-- interesting, but I'd rather use CI to check things instead of git hooks