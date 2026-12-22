# KEEN.uz backend

The Django API behind [KEEN.uz](https://github.com/archon1999/keenuz). Teachers can assign work to groups, and students can submit code and track contest results. The [Angular frontend](https://github.com/archon1999/keen-frontend) lives in a separate repository.

**Python 3.12 · Django 4.2 · Django REST Framework · Channels · Django Q**

## Follow a contest request

A good place to start is `GET /api/contests/`.

| Step | Where to look |
| --- | --- |
| Resolve the URL | [API routes](core/urls.py) and the [contest router](apps/contests/urls.py) |
| List or retrieve contests | [ContestsViewSet](apps/contests/views/contest.py) provides the read-only endpoints. |
| Shape the response | [ContestSerializer](apps/contests/serializers/contest.py) includes dates, status, category and the numbers of problems and contestants. |
| Assign a problem | [ContestProblem](apps/contests/models/contest_problem.py) links a problem to its contest, letter and point value. |

## What happens after a submission?

1. An [Attempt](apps/problems/models/attempt.py) records the user, problem, language, source code and verdict.
2. The [save signal](apps/problems/signals.py) queues a check for attempts marked `IN_QUEUE` and notifies the channel for that attempt.
3. The [WebSocket consumer](apps/ws/consumers.py) sends an `attempt-update` event with the verdict, execution time, memory use, test number and score.

The queue calls `apps.judge.checker.check`. That worker is missing from this repository, so running the API alone won’t evaluate submissions.

[Group assignments](apps/home/views/group_daily_task.py) · [Dependencies](pyproject.toml)
