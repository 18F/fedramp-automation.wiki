# Project Architecture

## General Project Architectural Decisions

* [Architectural Decisions were recorded](https://github.com/18F/fedramp-automation/blob/master/documents/adr/0001-record-architecture-decisions.md)
* [Release and versioning strategy](https://github.com/18F/fedramp-automation/blob/master/documents/adr/0002-git-release-version-strategy.md) - Releases are published via Github Releases and versioned with "Spock versioning."
* [Team permissions management](https://github.com/18F/fedramp-automation/blob/master/documents/adr/0003-github-management-teams.md) - Project followed GSA TTS Recommendations for GitHub team organization
* [Usage metrics data collection](https://github.com/18F/fedramp-automation/blob/master/documents/adr/0004-use-github-wiki-operational-docs.md) - Collection of usage metrics is performed by the [Digital Analytics Program](https://digital.gov/guides/dap/), and previously, Google Forms.

## Code Specific Architectural Decisions
* [XML and Schematron](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0002-xml-schematron-usage.md) - XML was originally chosen as the basis for validations due to the usage of XML technologies in OSCAL. This was continued throughout the project, which allowed easier integration with the NIST toolchain.
* [XSLT Library](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0003-saxon-he-xslt-engine-usage.md) - The choice of Schematron for validation required the usage of an XSLT processor. Several processors were evaluated, with the Saxon suite chosen as the only viable XSLT 3.0 option.
* [XSLT integration within Schematron](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0004-xslt-function-library.md) - To augment the limited functionality of Schematron, XSLT is directly utilized.
* [Shell-based validation pipeline](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0005-pipeline-execution-design.md) - The decision was made to focus on shell-based development as the needs of the community had not (and still have not) been fully expressed.
* [XProc pipelining was investigated](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0006-evaluate-xproc-pipeline.md) - Ultimately the level of effort required was deemed outside the scope of the project and likely to interfere with FedRAMP validation development.
* [Client-side validation web interface](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0007-web-frontend.md) - Initially intended for internal testing, as a proof-of-concept, and as a readable report to review validation results. It evolved into a tool used by vendors, Cloud Service Providers (CSPs), and third-party assessment organizations (3PAO) for validation of OSCAL deliverables.
* [Attachment validation policy is minimal](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0008-attachment-validation.md) - Due to complexity of inputs and considerable number of possible filetypes, attachment validation was mostly left to post-validation processes (as yet undefined) and manual review by FedRAMP reviewers as is current practice.
* [Multi-document Validation Rules](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0009-multi-document-rules.md) - This was a major aspect of the Phase 4 work.  Basic validations are available, based on existing FedRAMP OSCAL Guides, for the four types of OSCAL documents.
* [Remote Resources](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0010-remote-resource-usage.md) - available via XSLT param element
* [DNS Validation](https://github.com/18F/fedramp-automation/blob/master/src/validations/docs/adr/0011-dns-validation.md) - available in schematron validation rules.

## Future Suggestions
* [SchXSLT](https://github.com/schxslt/schxslt) - Port to use of this for Schematron evaluation.  Current transpilation tool is no longer being developed.
* [Saxon-EE integration](https://www.saxonica.com/saxon-js/index.xml) This would allow for web based OSCAL Schema validation.  Has a monetary cost and not tested for use with the current online tool.
