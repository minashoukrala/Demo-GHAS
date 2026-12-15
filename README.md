# Introduction to CodeQL

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="200px" />

Hey minashoukrala!

Mona here. I'm done preparing your exercise. Hope you enjoy! 💚

Remember, it's self-paced so feel free to take a break! ☕️

[![](https://img.shields.io/badge/Go%20to%20Exercise-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/minashoukrala/Demo-GHAS/issues/1)

## Scanner demo

- **Dependabot:** [`demo/dependabot`](demo/dependabot) pins `follow-redirects` to the known-vulnerable `1.14.1` for the dependency graph. Do not install or run the fixture. On a disposable demo repository, make the fixture available on the default branch and enable the dependency graph and Dependabot alerts. The schedule in [`.github/dependabot.yml`](.github/dependabot.yml) configures version updates; it does not turn alerts on.
- **Secret scanning:** With secret scanning enabled in the demo repository, create a custom pattern whose secret format is `DEMO_SECRET_[A-F0-9]{24}`. Once the fixture is on GitHub, dry-run the pattern to find the random, noncredential marker in [`demo/secret-scanning.txt`](demo/secret-scanning.txt). Publish the pattern only if you want to create alerts. Built-in provider patterns are not expected to match this marker.
- **CodeQL:** Follow the [default setup instructions](.github/steps/1-step.md) to scan the existing Python app. Use the [exercise's saved result](.github/images/code-scan-results.png) to show what a pull request finding looks like without introducing a new runtime vulnerability.

