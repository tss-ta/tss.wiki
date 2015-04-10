Предлагаем к рассмотреть и по мере сил использовать следующие практические правила, хорошо себя зарекомндовавшие на реальных проектах:

## Ensure what you commit will work
Run build, unit tests (plus integration test, plus behavioral tests if needed) on local machine.

## Take responsibility for your commit
After a commit, monitor Jenkins and ensure that build, unit tests, integration test, behavioral tests all passed.

## Don't 'commit and run'
If you are planning on going to a meeting, lunch or home after a commit then don't commit, delay your commit until a time you can monitor the build.

## Don't make thing worse
Avoid commiting onto a red build, instead try to fix the build before the commit.

## Fix the build fast... or else!
Build and unit test failures must be fixed in 1 hour. Any longer and the commit should be reverted.

## Be responsible
Everyone should be responsible for monitoring the build. Use the responsible feature in Jenkins when you are taking the action to fix the issue.

## Be vigilant
Everyone should monitor the build every day. Get into the habit of checking Jenkins frequently.

## Nothing is more important then fixing things
There is no excuse for not fixing problems because you have other priorities. Feel free to pull other people out of meeting if they have broken the build.