# My notes for the first few dates while I'm sill learning the codebase

## Process

* [ ] Where are the issues tracked? Asana?
* [ ] The VPN config does not seem to support nor block IPv6 traffic, leading
  to a possibility for unprotected connections.
* [ ] Why aws-vault rather than `op` AWS plugin?
* [ ] Can I edit instructions on slab? Obsolete link to aws-vault

## Backend repo

* [ ] Outdated Django version (4.2, LTS support ended on spring 2026).
* [ ] Tests take forever to run. Maybe in the AI era it's fine, but generally
  this means they are not executed often enough.
* [ ] Quite a few PRs are hanging in the repo - why?
* [ ] Intermittent test failures - throttling ones are expected on an overloaded
  box, but then got this:
    `ERROR termius/apps/team/tests/grpc/sso/sso_team_member_join_grpc_test.py::test_joining - django.db.utils.OperationalError: database is locked`
