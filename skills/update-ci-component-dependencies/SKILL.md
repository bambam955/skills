---
name: update-ci-component-dependencies
description: Goes through a GitLab CI Component project and updates all relevant dependencies. Used when asked to update dependencies in a component.
license: MIT
metadata:
  author: MRX Technology, Inc.
  version: "0.1.0"
  source: https://gitlab.com/mrs-electronics/dx/agent-skills
---

# Update CI Component Dependencies

[GitLab CI Components](https://docs.gitlab.com/ci/components/) are an extremely useful tool for creating complex CI templates in GitLab.

It's important to keep their dependencies up to date.

When updating dependencies in a component, you should look for the following to update:

- Other components imported into a component
- Docker image tags
- System-level packages (may be installed in custom Docker images or at job execution time)
- Language-specific deps: Go modules, Node.js packages, etc.

Ensure that documentation is not left out of date too.

## References

- [Manage CI component dependencies](https://docs.gitlab.com/ci/components/#manage-dependencies)

## Constraints

- Avoid pinning patch-level tags for Docker images, because doing so causes new images to get downloaded when it wasn't really necessary.
  - Example: pin `python-3.14-alpine` instead of `python-3.14.1-alpine`
