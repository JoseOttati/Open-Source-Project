<frontmatter>
  title: "COMP 312: Changes in This Fork"
</frontmatter>

# Changes in This Fork

This page summarises the work done in this fork for COMP 312 at Loyola University Chicago, and what is still left to do.

## The problem

TEAMMATES' back end defines every query parameter key (for example `courseid` or `fsname`) in `Const.ParamsNames`. The front end needs the same keys when it calls the API. Before this work, many front-end services typed the keys as plain strings, such as `entitytype: 'instructor'`. If a key changed in Java, the front end would keep sending the old string and nothing would warn us.

Upstream issue [#14360](https://github.com/TEAMMATES/teammates/issues/14360) asked for those keys to be shared with the front end instead.

## How the fix works

1. `src/main/java/teammates/ui/constants/QueryParamKeys.java` lists the keys the front end may use. Each entry points to the matching value in `Const.ParamsNames`.
2. Running `./gradlew generateTypes` writes those keys into `src/web/types/api-const.ts` as a TypeScript enum.
3. Front-end services import that enum and use computed keys, such as `[QueryParamKeys.ENTITY_TYPE]: 'instructor'`, instead of plain strings.

Every key still resolves to the same string, so the requests the app sends are unchanged.

## Pull requests

| PR                                                             | What changed                                                                                                                                | Files       |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| [#1](https://github.com/JoseOttati/Open-Source-Project/pull/1) | Added a fork notice to the README                                                                                                           | `README.md` |
| [#2](https://github.com/JoseOttati/Open-Source-Project/pull/2) | Added 13 keys to `QueryParamKeys.java` and regenerated `api-const.ts`                                                                       | 2 files     |
| [#3](https://github.com/JoseOttati/Open-Source-Project/pull/3) | Replaced 9 hard-coded feedback question, response and comment ID keys                                                                       | 4 services  |
| [#4](https://github.com/JoseOttati/Open-Source-Project/pull/4) | Replaced 6 hard-coded keys: `intent` (4), `studentemail` and `captcharesponse`                                                              | 2 services  |
| [#5](https://github.com/JoseOttati/Open-Source-Project/pull/5) | Replaced the last 13 hard-coded keys: `entitytype`, `isinrecyclebin`, `notifydeadlines`, `timezone` and the account verification request ID | 3 services  |

Keys added in PR #2: `FEEDBACK_QUESTION_ID`, `FEEDBACK_RESPONSE_ID`, `FEEDBACK_RESPONSE_COMMENT_ID`, `ENTITY_TYPE`, `INTENT`, `TIMEZONE`, `INSTITUTE_ID`, `ACCOUNT_VERIFICATION_REQUEST_ID`, `ACCOUNT_VERIFICATION_REQUEST_STATUS`, `IS_IN_RECYCLE_BIN`, `NOTIFY_ABOUT_DEADLINES`, `STUDENT_EMAIL` and `USER_CAPTCHA_RESPONSE`.

Services changed in PRs #3 to #5:

- `src/web/services/account.service.ts`
- `src/web/services/course.service.ts`
- `src/web/services/feedback-questions.service.ts`
- `src/web/services/feedback-response-comment.service.ts`
- `src/web/services/feedback-responses.service.ts`
- `src/web/services/feedback-sessions.service.ts`

## Status

Issue #14360 is complete in this fork for the front-end services: all 28 hard-coded query parameter keys found there now use `QueryParamKeys`. One place that looks like a key was left alone on purpose: `intent: request.intent` in `submission-receipt.service.ts` is a property of a method argument, not a query parameter.

## Unfinished and contemplated changes

These were not done this semester. They are listed so that anyone continuing the fork knows where to start.

- **Use the constants in the tests.** Some service tests, for example `course.service.spec.ts` and `feedback-sessions.service.spec.ts`, still build the expected request parameters with plain strings such as `entitytype` and `timezone`. The tests pass, because the strings are the same, but they would not catch a renamed key.
- **Email and state keys.** Our original plan also included shared constants for some email and state parameters that the front end does not use yet. These were left out to keep the pull requests small.
- **Refresh the timezone snapshots.** Six snapshot tests in `instructor-courses-page.component.spec.ts` fail because the saved snapshots contain daylight-saving time offsets. They fail on the original TEAMMATES code too, so they are not caused by this work, but the snapshots should be regenerated.
- **Audit the back end.** We only looked at the front end. Java code that builds URLs with plain strings instead of `Const.ParamsNames` has not been checked.
- **Review before merging.** Some pull requests in this fork were merged without a review from another contributor. Future changes should be reviewed first, as upstream TEAMMATES required.

See [TESTING.md](TESTING.md) for how the changes were tested.
