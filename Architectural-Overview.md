This document will outline:

- core architectural choices made by the project team
  * General Project Architectural Decisions
    * [Architectural Decisions will be recorded](https://github.com/18F/fedramp-automation/blob/master/documents/adr/0001-record-architecture-decisions.md)
    * [No specific release strategy was recorded](https://github.com/18F/fedramp-automation/blob/master/documents/adr/0001-record-architecture-decisions.md) Unofficially the project attempted to release on a bi-weekly basis.  However, the updated code was always available after merge to the 18F main repo.
    * [Spock versioning was chosen as the versioning strategy](https://github.com/18F/fedramp-automation/blob/master/documents/adr/0002-git-release-version-strategy.md). 
    * [Project followed GSA TTS Recommendations on GitHub team organization](https://github.com/18F/fedramp-automation/blob/master/documents/adr/0003-github-management-teams.md.
    * [Operational docs were stored in GitHub Wiki](https://github.com/18F/fedramp-automation/blob/master/documents/adr/0004-use-github-wiki-operational-docs.md).
    * [Collection of Usage Metrics was via DAP and Google Forms at various points in the project](https://github.com/18F/fedramp-automation/blob/master/documents/adr/0004-use-github-wiki-operational-docs.md).
  * Code Specific Architectural Decisions
    * [XML and Schematron](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0002-xml-schematron-usage.md) - XML was originally chosen as basis of validations due to familiarity of NIST developers with XML technologies.  This was continued throughout the project after review by 10X.  This allowed easier integration with NIST toolchain.
    * [The choice of Schematron for validation meant the requirement of an XSLT processor for transpilation](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0003-saxon-he-xslt-engine-usage.md).  Several processors were evaluated.  Saxon HE was chosen for widest usage and ease of itegration.
    * [XSLT integration within Schematron was supported](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0003-saxon-he-xslt-engine-usage.md).  This allowed for reduced learning curve by developers already familiar with XSLT and a reduce reliance on duplicated code within the Schematron.
    * 

- high-level rationale with links to appropriate ADRs
- potential considerations for future changes
