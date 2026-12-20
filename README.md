# Pocus Community License

The source-available license Pocus Software uses for its projects. It is not an open source license.

- [PCL-1.1.txt](PCL-1.1.txt) is the current version.
- [PCL-1.0.txt](PCL-1.0.txt) remains available as the previous version.
- [templates](templates): the name policy, contributor agreement and pull request template that go with it.

## Summary of version 1.1

The license text is what counts. This summary is not part of it.

- You may use, run, read, change and fork the software for free.
- You may not sell it, put it behind a paywall, or charge for access to a server, website, app or service that runs it.
- You may not charge for anything the software provides, such as its features, game modes, perks or queue priority.
- If you share a changed version, it must stay under this license, with full readable source code.
- Addons and content you make yourself are yours. You may sell them, charge for access or perks within them, and keep them private, as long as payments give no access to or advantage in what the software provides.
- You may use AI tools for development, including debugging and refactoring. Check that the service terms and settings exclude reuse of your inputs and outputs for model development.
- Training models, collecting training data or using AI to recreate the software requires written permission, even for non-commercial projects.
- A fork released as its own project needs its own name.
- German law applies.

For other permissions, including commercial use, contact info@pocus.software.

## What changes in 1.1

Version 1.0 already restricts AI training and cloning. Section 6 of version 1.1 clarifies how those rules apply to forks, service providers, automated collection and synthetic data. For example, indexing a fork to answer questions about its code is allowed under the tool conditions above. Indexing the same fork to build a training dataset requires written permission.

The JSON line in Section 6 is a Pocus-specific notice. Keep it with the license. Crawlers may not recognize it. On a domain you control, you can also use the [TDM Reservation Protocol](https://www.w3.org/2022/tdmrep/). Its blanket reservation covers more than AI training. Check the scope and publish the applicable permissions before enabling it. A file in a GitHub repository does not set HTTP headers on GitHub.

## Using 1.1 in a project

1. Copy `PCL-1.1.txt` into the project root as `LICENSE`.
2. Fill in the Required Notice at the top: project name, first year of publication and repository URL. Leave the rest of the text unchanged.
3. Copy `templates/NAME_POLICY.md` and `templates/CONTRIBUTING.md` into the project root, and `templates/pull_request_template.md` into `.github/`. Replace `[Project name]` and `[repository]`.
4. Set the project's license metadata, for example `license 'Pocus Community License 1.1 or later'` in `fxmanifest.lua`, or `"license": "SEE LICENSE IN LICENSE"` in `package.json`.
5. Add a License section to the project README with a link to `LICENSE`.

## Versions

A published version is never changed. Changes to the wording go into a new version, such as 1.2 or 2.0, in a new file next to the old one. Projects whose Required Notice says "or any later version" let their users choose a later version.

## Using this text

Copyright (c) 2026 Pocus Software. Everyone may copy and share verbatim copies of this license text, but changing it is not allowed. The license names Pocus Software as the licensor, so it only works for Pocus Software projects.
