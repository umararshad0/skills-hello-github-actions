# Hello GitHub Actions

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="200px" />

This repository completes the GitHub Skills **Hello GitHub Actions** exercise.

## Welcome workflow

The workflow in [`.github/workflows/welcome.yml`](.github/workflows/welcome.yml):

- Runs when a pull request is opened.
- Uses the latest Ubuntu Actions runner.
- Posts `Welcome to the repository!` to the pull request using GitHub CLI.
- Requires `pull-requests: write` permission.

## Exercise steps

1. Create the `welcome-workflow` branch.
2. Add the workflow trigger and permissions.
3. Add a job and runner.
4. Add a `gh pr comment` step.
5. Open and merge a pull request to enable the workflow on `main`.

[Open the exercise issue](https://github.com/umararshad0/skills-hello-github-actions/issues/1)

---

&copy; 2025 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)

