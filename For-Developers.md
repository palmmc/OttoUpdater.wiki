# For Developers❗
**OttoUpdater** relies on github links in the project manifest to find updates.

For your plugin to be found by **OttoUpdater**, make sure you complete the following:
- In your `pyproject.toml` file, add/implement the following with your plugin's repo:

  ```
  [project.urls]
  Homepage = "https://github.com/example/repo"
  ```
- Make sure you have at least one release available, and that one is marked as `latest`.
- Make sure the release's tag has a version matchable to the plugin's version (as defined in your `pyproject.toml`).
  - **Acceptable Examples:** `1.0.0`, `beta-0.2`, `v1.3.2-ReleaseC1`
  - **Will NOT Work:** `newbeta`