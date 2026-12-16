web interface for testing “the new internet”: https://djinn-testing-dpq8kcp73y7m.edgeone.dev

## CircleCI releases

The `main` branch runs the release artifact check, creates a CircleCI deploy
marker, triggers the EdgeOne deployment hook, and smoke-tests the live site
before marking the release successful. Failed and canceled deployments update
their markers accordingly.

Configure a CircleCI context named `edgeone-production` with:

- `EDGEONE_DEPLOY_HOOK_URL`: deployment endpoint. It must accept a POST with
  JSON containing the `target_version` Git commit SHA.
- `EDGEONE_ROLLBACK_HOOK_URL`: rollback endpoint. It must accept the same JSON
  payload and restore that commit.
- `EDGEONE_BASE_URL`: URL to smoke-test after deployment or rollback.

Run a rollback using `.circleci/rollback.yml` as the pipeline config and pass
the target commit SHA as the CircleCI deploy `target_version`. The rollback
uses the same deploy marker and release validation lifecycle as deployment.
