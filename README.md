# platform-ci

Part of **nbwise-lab**, a personal learning lab: building a multi-account AWS platform
with Terraform and GitHub Actions.

This repository holds the reusable GitHub Actions workflows that run Terraform for the
other repositories in the lab. Callers use a release tag (`@vX.Y.Z`), never a branch.
Release tags can't be moved or deleted.
