## Code Style & Conventions

We follow the [Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/tree/master/react) for all code. Style issues not addressed in the Guide should be decided amongst the team and documented here.

### Conventions Not Discussed in the [Airbnb Guide](https://github.com/airbnb/javascript/tree/master/react)

- Use two spaces for indentation. There should be no tab characters in our files.
- Leave one trailing newline at the end of the file. If you don't do this, Github will point it out in diffs, and we want to avoid that, since it's visual noise in code reviews.
- Per Dan Abramov's comments in [this create-react-app issue](https://github.com/facebook/create-react-app/issues/2696), do not use the `devDependencies` section of the `package.json`. 
- When merging PRs, please use the "squash and merge" option from the dropdown on GitHub.
- When creating PRs, please create them in this repo, and not in your own fork of this repo. Doing so makes it much easier for us to check out your work on our own machines. It's the difference between just checking out a branch and having to clone an entirely new fork of the repo.

If you have concerns or questions about any of the above please talk to @maxkwallace.

## Generators

create-react-app doesn't include command-line generator tools to e.g. speed up creating new Components. I found two projects that address this need:

- https://github.com/diegohaz/generact
- https://www.npmjs.com/package/generate-react-component