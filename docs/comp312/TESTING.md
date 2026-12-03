<frontmatter>
  title: "COMP 312: Testing Procedure"
</frontmatter>

# Testing Procedure

This page explains how to check the changes described in [CHANGES.md](CHANGES.md), and what results to expect. Run every command from the root of the repository.

## 1. Set up

You need Node.js and a Java JDK, as described in [Getting Started](../getting-started.md).

```sh
npm ci
./gradlew createConfigs
```

`createConfigs` creates `src/web/environments/config.ts`. Without it, the front-end tests fail with `Could not resolve './config'`.

## 2. Lint and formatting

Run ESLint and Prettier on the files this work changed:

```sh
npx eslint src/web/services/account.service.ts src/web/services/course.service.ts \
  src/web/services/feedback-questions.service.ts src/web/services/feedback-response-comment.service.ts \
  src/web/services/feedback-responses.service.ts src/web/services/feedback-sessions.service.ts
npx prettier --check src/web/services/*.service.ts
```

**Expected:** no ESLint errors, and Prettier reports that all matched files use Prettier code style.

To lint the whole project the way CI does, run `npm run lint`.

## 3. Generated types match the Java keys

The front-end enum is generated from `QueryParamKeys.java`. This check makes sure the committed `api-const.ts` is up to date, which is what the "API Type Definitions Check" workflow does in CI.

```sh
./gradlew generateTypes
git diff --exit-code -- src/web/types/
```

**Expected:** the second command prints nothing and exits with code 0.

## 4. Unit tests for the changed services

```sh
npx ng test --watch=false \
  --include src/web/services/account.service.spec.ts \
  --include src/web/services/course.service.spec.ts \
  --include src/web/services/feedback-questions.service.spec.ts \
  --include src/web/services/feedback-response-comment.service.spec.ts \
  --include src/web/services/feedback-responses.service.spec.ts \
  --include src/web/services/feedback-sessions.service.spec.ts
```

**Expected:** 6 test files and 72 tests pass. These tests check the exact query parameters each service sends, so a wrong or misspelled key would make them fail.

## 5. Full front-end test suite

```sh
npm test -- --watch=false
```

**Expected:** 1,464 of 1,470 tests pass (294 of 295 test files).

The 6 failures are all in `src/web/app/pages-instructor/instructor-courses-page/instructor-courses-page.component.spec.ts`. They are snapshot tests whose saved timezone offsets were recorded during daylight-saving time (for example, `Africa/Cairo` saved as UTC +03:00 but shown as +02:00 now). These failures are not caused by this work:

- they fail the same way with the PR #5 changes removed, and
- they fail the same way on the last TEAMMATES commit before the fork (`beac847`), with 6 failed and 13 passed in that file.

## 6. Manual check in the running app

This procedure has not been run as part of the results above. It is a way to see with your own eyes that the requests are unchanged.

1. Start the back end and front end as described in the [development guide](../contributing/development-guide.md), and log in as an instructor on the local dev server.
2. Open the browser's developer tools and go to the **Network** tab.
3. Do each of the actions below, and check that the request URL contains the key shown:

   | Action                                             | Key to look for                |
   | -------------------------------------------------- | ------------------------------ |
   | Open the instructor courses page                   | `entitytype=instructor`        |
   | Open the instructor sessions page                  | `isinrecyclebin=false`         |
   | Open the sessions recycle bin                      | `isinrecyclebin=true`          |
   | Save a session after changing a deadline extension | `notifydeadlines=`             |
   | Open a feedback question or response               | `questionid=` or `responseid=` |

4. **Expected:** each request uses the same key names as before the change, and every page loads without errors in the console.

## Results at the end of the semester

| Check                                | Result                                               |
| ------------------------------------ | ---------------------------------------------------- |
| ESLint and Prettier on changed files | Pass                                                 |
| `generateTypes` produces no diff     | Pass                                                 |
| Unit tests for changed services      | 72 of 72 pass                                        |
| Full front-end suite                 | 1,464 of 1,470 pass (6 known failures, listed above) |
| Manual check in the running app      | Not run                                              |
