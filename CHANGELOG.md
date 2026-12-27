# Changelog

What changed in each release of Reckon. Installs update to the newest release; see
[docs/deploy.md](docs/deploy.md#updates-and-versions).

## Unreleased

- github/codeql-action 4.39.7 in the security workflows, which fixes GHSA-r4rr-x8p7-qv2x.

## 0.1.2 (2026-12-16)

- Images are built with the Go version in `backend/go.mod` (now 1.27.5) instead of the
  one in the build image, so a Go security fix reaches the image with the go.mod bump.
- Go 1.27.5 and golang.org/x/net 0.64.0 (with x/crypto 0.60.0, x/sync 0.25.0, x/sys
  0.50.0 and x/text 0.44.0), which fix GO-2026-7037, GO-2026-7038, GO-2026-7039,
  GO-2026-7049, GO-2026-7051 and GO-2026-7052.

## 0.1.1 (2026-11-17)

- The worker image builds for armv7 (32-bit Raspberry Pi) again, so the release publishes
  every image. 0.1.0's release build stopped there.

## 0.1.0 (2026-11-17)

The first release: practice for the numerical reasoning tests used in job applications.

- Four kinds of question, each with nine levels: number series, number grids, number
  figures and function boxes, generated fresh every time.
- Lessons of eight questions with instant feedback. Six right on your own moves a skill up a
  level.
- A **Hint** under every question: how to think about this kind of question, and a pointer
  for this one that doesn't give the answer away.
- **Show solution**: a plain-language walkthrough, one step at a time, highlighting the boxes
  each step is about.
- Adaptive mock tests, full (15 questions, 30 minutes) or quick (8 questions, 12 minutes),
  scored as a stanine from 1 to 9 with its margin of error, the score per question type and
  what to practise next.
- Progress: test results over time, accuracy and pace per question type, four weeks of
  activity, and every lesson and test to review with its worked solutions.
- XP, a daily goal and a streak, with an optional evening reminder when the streak would
  break.
- Each person's practice is private to them, the owner included; download it as a file or
  start again from **Me**.
- Built on plasto: setup code, accounts for a household, rate-limited sign-in, a locked-down
  container, nightly backups, signed images and security scans. Includes Shoppa's fix for push
  notifications on iPhones and Troye's fix for missed-job checks.
