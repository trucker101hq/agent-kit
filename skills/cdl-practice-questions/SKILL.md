---
name: cdl-practice-questions
description: Quiz someone on the CDL knowledge tests (general knowledge, air brakes, combination vehicles, hazmat, tank, doubles/triples, passenger, school bus, pre-trip inspection) with sourced practice questions. Use when someone is studying for a CDL permit or endorsement test.
---

# CDL practice questions

1. Ask which test they are taking. Everyone needs `general-knowledge`. Class A usually also needs `combination-vehicles` and `air-brakes`.
2. Call `get_practice_questions` on `https://trucker101.com/mcp` with `subject` and `count` (up to 20). Without MCP: `GET https://trucker101.com/api/v1/questions/SUBJECT/public`, where `answer` is the zero-based index of the right option.
3. Ask one question at a time. Do not show the answer until they reply.
4. After each reply, give the correct option, the `why` text and the source link.

The passing score is 80%. These are original practice questions, not real test questions, and state tests can include state rules. Point people to their state's CDL manual as well.

The full mock exams are at `https://trucker101.com/cdl-practice-test/SUBJECT/`.
