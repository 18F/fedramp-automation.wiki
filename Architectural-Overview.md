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
    * [Shell-based validation pipeline](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0005-pipeline-execution-design.md) - The decision was made to focus on shell-based development as the needs of the community had not (and still have not) been fully expressed.
    * (XProc pipelining was investigated](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0006-evaluate-xproc-pipeline.md) - Ultimately the level of effort required was deemed outside the scope of the project and likely to interfere with FedRAMP validation development.
    * [Client-side Validation user Interface was developed](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0007-web-frontend.md) - Initially this was designed for proof of concept, internal testing, and display for FedRAMP reviewers' feedback.  It evolved into use by 3PAO users for validation of their OSCAL deliverables prior to/during FedRAMP review.
    * [Attachment validation policy is minimal](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0008-attachment-validation.md) - Due to complexity of inputs and considerable number of possible filetypes, attachment validation was mostly left to post-validation processes (as yet undefined) and manual review by FedRAMP reviewers as is current practice.
    * [Multi-document Validation Rules] (https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0009-multi-document-rules.md) - This was a major aspect of the Phase 4 work.  Basic validations are available, based on existing FedRAMP OSCAL Guides, for the four types of OSCAL documents.
    * [Remote Resources](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0010-remote-resource-usage.md) - available via XSLT param element
    * [DNS Validation](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0011-dns-validation.md) - available in schematron validation rules.

- high-level rationale with links to appropriate ADRs 
  {Perhaps this was combined with the above?}
- potential considerations for future changes
  * [SchXSLT](https://github.com/schxslt/schxslt)
    Port to use of this for Schematron evaluation.  Current transpilation tool is no longer being developed.
  * [Saxon-EE integration](https://www.saxonica.com/saxon-js/index.xml)
    This would allow for web based OSCAL Schema validation.  Has a monetary cost and not tested for use with the current online tool.
  * 
