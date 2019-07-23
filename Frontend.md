## Code Style & Conventions

We follow the Airbnb [React/JSX](https://github.com/airbnb/javascript/tree/master/react) and [JavaScript](https://github.com/airbnb/javascript) Style Guides for all code. Style issues not addressed in the Guide should be decided amongst the team and documented here.

### In Particular:

- Use two spaces for indentation. There should be no tab characters in our files.
- [Leave a trailing newline at the end of files](https://github.com/airbnb/javascript#whitespace--newline-at-end). If you don't do this, Github will point it out in diffs; we want to avoid that, it's visual noise.

### Conventions Not Discussed In Either Guide:

- Per Dan Abramov's comments in [this create-react-app issue](https://github.com/facebook/create-react-app/issues/2696), do not use the `devDependencies` section of the `package.json`. 
- When merging PRs, please use the "squash and merge" option from the dropdown on GitHub.

If you have concerns or questions about any of the above please talk to @maxkwallace.

## Generators

create-react-app doesn't include command-line generator tools to e.g. speed up creating new Components. I found two projects that address this need:

- https://github.com/diegohaz/generact
- https://www.npmjs.com/package/generate-react-component