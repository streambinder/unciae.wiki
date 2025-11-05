# Commit

Ensure proper instrumentation and standards, prior to committing code changes.

## Steps

### Dependencies

Make sure all dependencies are up to date.

### Documentation

Make sure every function, method, and struct is documented with the appropriate doc comments.
Make them as concise as possible.
No arguments/return description type of comments are required.

#### Language specifics

##### Golang

Follow https://go.dev/doc/comment.

### Instrument

Ensure the changes in the codebase are instrumented with the appropriate logging statements, making sure the logging platform is consistent across the codebase (no bare print statements)

#### Language specifics

##### Golang

Preferred library: https://github.com/rs/zerolog.

### Test

For all projects that already have some sparse unit test defined, make sure all tests pass and with at least 90% coverage (leaving out only untestable code e.g. init() functions).
Do not alter in any way the non-testing code to simplify unit testing.
Remove redundant tests whose tested codepaths are already covered by other tests.

#### Language specifics

##### Golang

The only external library to be used is: https://github.com/bytedance/mockey.

### Lint

Run https://github.com/nektos/act to make sure every check performed by GitHub Actions passes.
If you're unable to even a single one of the jobs in the GitHub Actions workflow, gently fail without proceeding to the next step.

#### Check specifics

##### Super-linter

Check out https://github.com/super-linter/super-linter?tab=readme-ov-file#run-super-linter-outside-github-actions to run it locally, since support for it in act is not yet available.

### Commit

Commit coherently with the changes in the codebase (splitting up the commit if necessary per impact area and type of change).
Make sure the commit message is concise and descriptive.
Commit title must not be longer than 60 characters.
Commit message body lines must not be longer than 100 characters.
Do not ever use emojis in the commit message.

# Commit-only

Commit coherently with the changes in the codebase (splitting up the commit if necessary per impact area and type of change).
Make sure the commit message is concise and descriptive.
Commit title must not be longer than 60 characters.
Commit message body lines must not be longer than 100 characters.
Do not ever use emojis in the commit message.