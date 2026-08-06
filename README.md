# Shiplight Depot CI test

Minimal smoke-test repository for validating Shiplight on Depot CI.

The Depot workflow is defined in .depot/workflows/e2e.yml and runs on pushes
to main and on pull requests.

Before triggering the workflow, add SHIPLIGHT_API_TOKEN to the Depot project's
CI secrets.
