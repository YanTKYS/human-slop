# human-slop

**Because humans produce slop, too.**

Someone moves the launch date and forgets the weekday. Someone types 〃 into a CSV because it worked on paper. Someone clicks Submit twice, to be sure.

human-slop is an [Agent Skill](https://agentskills.io) for making work that survives this. It does not hide human sloppiness; it uses it as test material.

| Mode | Question it helps answer | What you get |
|---|---|---|
| **Inject** | Would our review catch a realistic human mistake? | A copy with a few planted mistakes, and a separate answer key |
| **Stress** | Does our app, form, converter, or agent cope with how people really use it? | Test cases with expected results, and observed results if they were run |

It is not a tool for making AI text look human, evading AI detection, or sprinkling random typos.

## Use it

The skill is one file, `SKILL.md`, with no dependencies. Put this repository in the skills folder your agent reads, and keep the folder name `human-slop`. For Claude Code, for example:

```bash
git clone https://github.com/YanTKYS/human-slop.git ~/.claude/skills/human-slop
```

For other agents, check their documentation for the location. If yours does not support skills, you can give it the contents of `SKILL.md` as instructions.

Then ask in your own words:

- "Use human-slop to plant three mistakes in `spec.md`. I want to test our review checklist."
- "Inject two subtle mistakes into this CSV, but leave the ID column alone."
- "Use human-slop to stress-test this booking form. Here is its spec. Don't run anything yet."

## Example: Inject into a specification

From a fictional set of room booking rules:

```diff
-Go-live: Friday, 2 April 2027
+Go-live: Friday, 5 April 2027
 Owner and contact for all questions: Community Centre Desk

-A booking can be cancelled free of charge up to 2 days before the booking date.
+A booking can be cancelled free of charge up to 3 days before the booking date.
 Example: for a booking on 20 April, cancelling on 18 April is free.

-- [ ] Send questions to the Community Centre Desk.
+- [ ] Send questions to the Library Services Desk.
```

The reviewer gets only the altered copy, not this diff. The answer key stays separate (shortened here):

| ID | Kind | Expected finding |
|---|---|---|
| S1 | Missed update | 5 April 2027 is a Monday, and the appendix still says 2 April |
| S2 | Contradiction | Under the 3-day rule, the example's 18 April cancellation is not free |
| S3 | Copy-paste leftover | The rules name the Community Centre Desk as the contact for all questions |

The full key also records the exact location, the text before and after, and the cause and impact.

## Example: Inject into a CSV

A CSV rarely explains itself, so the reviewer also gets its rules. They say what is correct without saying what was changed:

- `booking_id` is unique to each booking.
- `room` is the actual room name in every row.
- `start` and `end` are on the same day, and `hours` is the time between them.
- `attendees` is a whole number from 1 to 20.

The altered copy still parses, with seven columns in every row:

```csv
booking_id,room,date,start,end,hours,attendees
B-101,Room A,2027-04-05,09:00,11:00,2,8
B-102,〃,2027-04-06,13:00,16:00,3,12
B-103,Room B,2027-04-06,10:00,12:00,2,6
B-103,Room B,2027-04-07,14:00,15:00,1,4
B-105,Room C,2027-04-08,09:00,14:00,4,20
```

| ID | Kind | Before → after | Expected finding |
|---|---|---|---|
| S1 | Private convention | `Room A` → `〃` | The room column must hold an actual room name |
| S2 | Copy-paste leftover | `B-104` → `B-103` | One ID is used for two different bookings |
| S3 | Missed update | `13:00` → `14:00` | 09:00 to 14:00 is 5 hours, not 4 |

## Example: Stress a booking form

The same rules say that attendees must be a whole number from 1 to 20, that full-width digits are accepted, that spaces around values are ignored, and that nothing is saved if a value is invalid. They say nothing about submitting twice.

These cases were run on Python 3.13 against a toy form handler written for this example. `␠` marks a space.

| ID | Situation | Input (date, attendees) | Expected | Status | Observed |
|---|---|---|---|---|---|
| T1 | Normal booking (control) | `2027-04-20`, `8` | Accept | Pass | Saved |
| T2 | Japanese input mode left on | `2027-04-20`, `８` | Accept as 8 | Pass | Saved as 8 |
| T3 | Date pasted from an email | `2027-04-20␠`, `8` | Accept, ignoring the space | **Fail** | Rejected as an invalid date |
| T4 | Headcount not settled yet | `2027-04-20`, `about 10` | Reject, save nothing | Pass | Rejected, nothing saved |
| T5 | Attendees left blank | `2027-04-20`, empty | Reject, save nothing | Pass | Rejected, nothing saved |
| T6 | Assumed April has 31 days | `2027-04-31`, `8` | Reject, save nothing | Pass | Rejected, nothing saved |
| T7 | Submit clicked twice | T1, sent twice | **Unspecified** | Observed | Two bookings saved |

T7 is not a failure, because the rules do not decide it. It is a question for whoever owns them.

## How it relates to existing techniques

None of the underlying ideas are new, and the boundaries are not sharp.

- **Fuzzing** generates many inputs automatically, often to find crashes or broken invariants. Stress designs a small number of cases from human situations and judges them against the specification. Both can produce malformed input.
- **Mutation testing** makes small changes to code to see whether the tests notice. Inject applies a similar idea to documents and tables as well as code, and is usually aimed at a reviewer rather than a test suite. It does not calculate a mutation score.

Use human-slop alongside these, not in place of them.

## Before you use it

- **Use synthetic or masked material.** Keep real personal data, secrets, production systems, and live records out of it.
- **Keep the altered copy out of real work.** It carries no visible warning, because a warning would tip off the reviewer. Delete it when the test is over.
- **Give reviewers the rules, but not the answers.** They need the altered copy and any rules required to judge it. The answer key, the chat that produced it, and the original all give the answers away.
- **Keep the answers out of shared threads.** If the copy and the answer key are in the same chat or issue, the review is not blind for anyone who can read it. That is fine for a demonstration. For a real test, pass the copy and its rules on separately, and give an AI reviewer a new session.
- **Check the answer key yourself.** An agent wrote it, so it can contain slop too.
- **Do not read too much into the results.** Catching three planted mistakes does not show that a review catches everything. This skill has not been benchmarked, and results vary by agent and model.

## 日本語の概要

人間の雑さを隠すのではなく、人間の雑さに耐えられるものを作るための Agent Skill です。

- **Inject**：文書・仕様書・コード・表の検証用コピーに、実務で起こりそうなミスを少数埋め込みます。正解データは別ファイルに分けるので、レビュー体制や AI エージェントがミスに気付けるかを試せます。
- **Stress**：アプリ、フォーム、AI エージェントなどについて、人が実際にしそうな雑な入力・操作のテストケースを設計します。仕様で決まっていない動作は、合否を付けず「未確定」として示します。

日本語で依頼すれば、日本語で成果物を作るよう指示しています。実在の個人情報や本番環境には使わないでください。

## License

[MIT](LICENSE)
