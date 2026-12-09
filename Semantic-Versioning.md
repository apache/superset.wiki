Apache Superset follows [Semantic Versioning](https://semver.org/), with a narrowly scoped exception for security fixes where backward compatibility cannot reasonably be preserved. Such fixes may be introduced in patch releases of supported release branches, provided that the incompatibility is necessary to remediate the vulnerability and is prominently documented alongside any required migration steps.

This document defines what constitutes a breaking change in Superset, how to communicate such changes, and how to manage the deprecation and eventual removal of functionality.

The goal is to minimize breaking changes, maintain backward compatibility wherever possible, and group planned breaking changes together in major releases. Requirements to defer breaking changes until a major release are subject to the security exception described in this document.

Major version increments should remain intentional, planned milestones in Superset's development. The security exception allows us to address vulnerabilities promptly without unnecessarily disrupting the planned major release cadence, advancing deprecation timelines, or shortening the support lifecycle of existing releases. Feature announcements and flagship release communications are independent of semantic version numbering.

### What is a breaking change?

*   CLI
    *   Removal of a command
    *   Addition of a required argument flag
    *   Removal of an argument flag in a way that removes functionality and could break any integrations
*   API
    *   Removing/changing the URL of a route
    *   Adding/renaming required parameters 
    *   Addition of a required header
*   Feature or Config Flags
    *   Removing a flag or switching the default in the config
    *   Removing a callable method that is defined in the configs or updating it in a way that would break its integration, such as adding or removing required arguments
*   Database migrations
    *   Migrations that take a lot of time and downtime or alternative methods of deployment needs to be accounted for or planned. 
    *  Destructive changes in data types, structure or nullable, i.e., reducing varchar amount, going from bigint to int, or changing the schema of a json blob, making a column not null when it was previously nullable.
*   UI 
    * Changes that remove existing functionality, such as a chart type or ability to select favorites. Inconsequential visual changes or small functional changes such as removing a tooltip or the removing the ability to color a label aren't considered breaking changes.
    * Changes that break an existing workflow without providing a clear alternative or require user intervention for the alternative to be applied.
* Superset UI
    * Any updates to the `ChartPlugin` class and its constructor arguments that break an existing visual plugin
*   User roles/permissions
    *   Changes that would remove current functionality for a user
    *   With discretion, any changes that give users a significant amount of permissions where they didn’t have permissions before could also be considered a breaking change and users should be given sufficient notification.
*   Python version upgrades
    *   Any changes that are version bumps in Python that would require users to upgrade their systems. We currently support the last three minor versions of Python.
*   SQLAlchemy version upgrades
    *   Any changes that are major version bumps in SQLAlchemy that would require users to upgrade their databases
*   Database connectors
    *   Any changes that would remove functionality for a particular database that is currently supported. 

### Best practices to make changes backward compatible

The following guidelines apply whenever backward compatibility can reasonably be maintained. In the case of security fixes, compatibility mechanisms such as feature flags, deprecated API endpoints, or legacy configuration options must not undermine the effectiveness of the security fix. The security exception described in this document takes precedence where these goals conflict.

*   CLI	
    *   Add a new command and keep the existing command. Prompt users of the old command that it is deprecated and encourage them to use the new one.
*   API
    *   Add new routes and leave the old routes intact. Message users in the changelog that the old API endpoints are deprecated and will be removed in the x.0 release.
    *   Alternatively for larger systemic changes, create a new API version.
*   Feature or Config Flags
    *   Before removing a flag that would create a breaking change, notate in the changelog and release notes that the flag/feature is deprecated and will be removed in the x.0 release. 
    *   When adding a new flag, the existing functionality should remain the default. Even though the new flag is in the base config file, it’s best to set the default to the “false” value of the flag. 
    *   Switching the default to “on” is a breaking change if the flag removes some functionality or breaks the UI (see other breaking change guidelines). Setting a flag to default to “on” should only be done in major release versions if the resulting change is a breaking change.
*   Database Migrations
    *  If a migration has a script that updates data to conform to new database schema, most deployment strategies will run the migration live with the existing code and then deploy the new code, causing downtime between when the migration is run and the new code is deployed. Therefore, be very cautious about changing database schemas. Below are some suggestions to avoid downtime:
    *  Optimize migrations and scripts to run without creating too much load on the database. Split them up and run separately when possible. 
    * Columns should not be renamed, and instead a new column with a new name should be added. An additional migration can remove the now unused column once all references to it are removed from code in a major release.
    * Columns should not be deleted, unless all references to it are removed from code in a previous release. The migration to delete the column should occur in a major release.
    * Schema changes such as JSON blob structure, reducing varchar limits, changing bigint to an int or making a column not null should be treated like column changes. Instead of changing the data structure in the same column, create a new column with the new schema or structure, copy the data to the new structure, and then point the code to the new column. In a later major release, remove the old column.
    * In the case of a column, schema or table name change, if a destructive migration (removal of a column or table) is in a major release and there is a migration in a previous version that has created a related new table or column with a code update, a note should be added to the changelog to encourage admins to first upgrade Superset to the latest minor version, deploy the code and run the migrations, and then to upgrade to the major version. This way code is deployed with the updated migration that adds a table or column first and then the destructive migration is run afterward.
*   UI
    *   Changing the look and adding features is considered backward compatible, but removing critical features is not. Put old functionality in a feature flag (default the flag with the old functionality to “false”) and remove the functionality with the “true” value of the flag. In the changelog, alert users of upcoming changes before removing the flag or changing the default to the new flag. 
*   User roles/permissions
    *   Instead of removing permissions, put the old functionality in a feature flag (default the old functionality to “false”) and remove the functionality with the “true” value of the flag. 
*   Python version upgrades
    *   Since we only support the last three minor versions, any minor Python version upgrades could require some users to upgrade their Python version. Therefore, minor Python version bumps should be considered breaking changes.
*   SQLAlchemy major version upgrades
    *   SQLAlchemy major upgrades should be carefully tested for cases where the upgrade would break integration for users that may be on an older database version that is no longer supported or with any loss of functionality. When in doubt, add the upgrade to a Superset major version release.
*   Database Connectors
    *   Instead of removing database functionality, put the old functionality in a feature flag (default the old functionality to “false”) and remove the functionality with the “true” value of the flag. 

### How to announce a breaking change in a PR

According to the [Conventional Commits specification](https://www.conventionalcommits.org/en/v1.0.0/#specification), a breaking change is indicated in a commit message by adding an ! to the prefix just before the colon, such as `feat!: replace old charts with different ones`. Breaking changes should continue to be identified as such in commit messages and PR labels, regardless of whether they require a major version increment.

Reviewers should only allow breaking changes to be merged when they are targeting a planned major release or qualify for the security exception described in this document. Wherever possible, reviewers should encourage authors to make changes backward compatible.

A `risk:breaking-change` label should be added to the PR, and the change should be documented in the changelog. For security fixes developed under embargo, these public notifications should be coordinated with the security disclosure process.

PR reviewers should also be diligent when looking at the code to identify if there are any breaking changes in the PR and make suggestions and recommendations to the author to label the PR as breaking if they feel it is warranted or even better, to make the code backward compatible.

A TODO: DEPRECATION marker should be added in the code with instructions describing what needs to be changed or removed when the deprecation period ends, including the intended removal version when known. Keep in mind that someone other than the original author may be removing the functionality, so clear instructions are helpful.

`UPDATING.md` should include a “Deprecated” section for any release introducing deprecations and a “Breaking Changes” section for any release introducing breaking changes, regardless of whether it is a major, minor, or patch release. This document should provide additional context beyond the PR commit message, including any necessary migration instructions. Relevant information should also be incorporated into the changelog and release notes.

### How to announce deprecations to users

The changelog should contain information about features that are deprecated, and clearly indicate when it is going to be permanently removed. I.e., "The feature flag “ANIMATED_WINDOWS” has been deprecated and will be removed in the 2.0 release." 

We should be able to automatically pull this from `UPDATING.md` into the changelog. 

When possible, it is encouraged to log a message to users when they are using a feature that is deprecated, and let them know that the feature will be removed soon. CLI logs are a good example.

We should try to give users a sufficient amount of time between deprecating and removing functionality, to allow them to update their integrations.

Security fixes qualifying for the security exception are not subject to a minimum deprecation or advance notice period when delaying the removal of functionality would leave users exposed to a vulnerability.

### How to announce breaking changes to users and contributors

The changelog for any release containing breaking changes should describe the changes and any actions users need to take to their codebase, configurations, integrations, databases, or charts before upgrading.

`UPDATING.md` should provide detailed migration instructions. Release notes should also highlight deprecations and breaking changes, potentially with less technical detail.

Breaking changes introduced under the security exception should be prominently identified in the release notes, changelog, and associated security advisory, including the reason for the incompatibility and any required migration steps.

### How to implement breaking changes upon a major version bump

Before a planned major release branch or release candidate branch is cut, contributors should review previously announced deprecations and merge the removal of functionality scheduled for that release into `master`.

The changelog, `UPDATING.md`, and `TODO: DEPRECATION` markers should serve as references for this process.

A major version increment does not automatically require the removal of all deprecated functionality. Deprecation timelines should be respected independently of version increments, and unrelated breaking changes should not be introduced solely because a major release is being cut.

### What if a breaking change is unintentionally introduced in a minor or patch release?

If an unintended breaking change is released, a patch release should be issued as soon as reasonably possible to correct the change or restore backward compatibility. The changelog for the affected release should highlight the incompatibility and encourage users to upgrade to the corrected version.

Restoring previously supported behavior does not require a major version increment.

Intentional breaking changes introduced under the security exception are not subject to this requirement, and corrective changes must not reintroduce a security vulnerability.

### Security exceptions to Semantic Versioning

Security fixes should preserve backward compatibility whenever reasonably possible. However, when a vulnerability cannot reasonably be remediated without introducing a breaking change, that change may be included in a minor or patch release of a supported release branch..

The following principles apply:

- Breaking changes must be limited to those necessary to remediate the vulnerability.
- Unrelated breaking changes must not be included under this exception.
- Security fixes should be backported to affected, supported release branches wherever reasonably possible, regardless of whether the fix introduces a breaking change.
- Breaking changes introduced under this exception must be prominently documented in , the changelog, release notes, and associated security advisories, including any necessary migration instructions.
- Documentation and public communications must follow the project's coordinated security disclosure process.
- Security fixes should not be delayed solely to accommodate a planned major release or deprecation schedule.

A major version release remains an option when appropriate, but is not required solely because a security fix introduces a breaking change.

This exception is intended to ensure that users can remain on supported release branches without having to undertake an unrelated major version upgrade to remain secure. It does not establish a general precedent for introducing breaking changes in minor or patch releases.

