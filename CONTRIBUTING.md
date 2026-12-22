## Contributing

Thank you for contributing to this project!

Please try to preserve the following format:
- Additions are inserted preserving alphabetical order
- Format your submission as follows:
  - Format: ``* [Name](https://example.com) - Short description, under 250 characters `License` [(Source code)](https://url.of/source-code)``
  - Keep the short description under 250 characters.
  - Add the project's corresponding [SPDX license identifier](https://spdx.org/licenses/), for example `GPL-3.0` or `Apache-2.0`. If SPDX does not cover the license or the project has no license, then the project will be listed as `Proprietary`.
  - Do not add a duplicate Source code link if it is the same as the main link.
  - Add matching tags between the name and description:
    - `Paid` 💰 - Paid application
    - `IAP` 💰 - Contains in-app purchases
    - `Ads` - Contains ads
    - `n-day trial` - Payment required after n days. Replace `n` with the number of days.
    - `Root` - Requires Shizuku to run in Root mode

Inclusion requirements:

- Closed source apps must be placed in [CLOSED_SOURCE.md](pages/CLOSED_SOURCE.md).
- Project must have an English landing page, readme, or documentation
- Project must not be deprecated by the developer
- Project must provide some kind of download link for the app (APK file, Play Store, F-Droid, ...)
- This list (and by extension ShizuStore) is curated and not an advertisement platform. An app is not guaranteed to be included just because it uses Shizuku. 
  - The app must provide some kind of significant feature that uses Shizuku. For example, apps that just use Shizuku to self-update themselves are not considered a significant usage of Shizuku.
  - Due to AI vibecoding, there is an extremely large amount of new projects appearing rapidly that often reinvent the wheel and provide the same feature set as existing apps already listed. If the list already contains several apps covering the same core functionality, a new app will generally not be accepted unless it offers a significant improvement or is popular enough in the community (e.g. a lot of downloads or stars).
  - Project must be mature and have been around for a few months. Brand-new projects with no real user base will generally not be accepted.
  - Low-effort, fully AI-generated clones and submissions that ignore these guidelines may be closed without further review.


Automated changelog:
* A changelog (sorted by date) is automatically generated and published here: https://github.com/timschneeb/changelog-awesome-shizuku
* Its main focus is to allow people to track new additions to the list more easily.
* To prevent changes from appearing in that changelog, you can add \[silent] into your commit message. **This should be done for grammar fixes, category changes, URL updates, and other minor adjustments.** Without \[silent], changes to existing items would bump them to the top on the changelog, which might not be desirable.
