<h3>Project: <a href="https://github.com/AmruthPillai/Reactive-Resume">Reactive Resume</a></h3>
<p>Pedro Magalhães - 202108756</p>
<p>Tomás Romão - 202400393</p>
<p>Korina Jurić - 202411535</p>
<h3>Maintainability Assessment</h3>
<p>After contributing to this project and addressing three issues, we assessed its maintainability across several dimensions using a <strong>Likert scale (1 = poor, 5 = excellent)</strong>:</p>

Artifact | Rating | Justification | Suggestions for Improvement
-- | -- | -- | --
Documentation | 4 | The README is comprehensive, setup instructions are clear, and there's a contributing guide. However, internal module or API-level documentation is limited. | Add developer-focused docs: architecture overview, component structure, APIs.
Source Code Quality | 4 | Clean, well-organized, and consistent codebase using modern tools (React, Tailwind, Zustand). Some complex components lack inline comments. | Add comments in complex components; enforce lint/style rules more strictly.
Community Support | 5 | Highly active maintainer and contributors. Issues and PRs are responded to quickly, and discussions are ongoing. | Maintain engagement by triaging stale issues and mentoring new contributors.
Issue Tracking | 4 | Well-labeled issues with good descriptions. Some older issues are outdated or inactive. | Regularly clean up stale issues and enhance templates with clearer reproduction steps.
Test Coverage | 2 | Very limited test coverage—most components don’t have unit or integration tests. | Introduce Jest/React Testing Library tests, especially for form logic and resume rendering.
Build/CI Integration | 5 | GitHub Actions set up for CI. Builds, type-checks, and linting are automated. | Add test coverage and performance checks in CI.


<h3>Overall Rating: <strong>B+ (Likert Score: 4 / 5)</strong></h3>
<p>Reactive Resume is a well-maintained, modern web app with great community engagement and clean code. However, test coverage and internal documentation are the main areas needing improvement. If they improve these, it would significantly increase long-term maintainability and ease for future contributors.</p>