Future development effort is required in a number of known areas. Some of these areas of development require architectural decisions to be made.

These future development paths are currently documented in the issue backlog, as well as proposed ADRs. This is a summary of known, future development considerations, with links to relevant background material.

## Technical work

### NIST SP 800-53 rev5

Relevant issue: [Create FedRAMP validations for SP 800-53 rev5](https://github.com/18F/fedramp-automation/issues/481)

Implement validations for NIST RMF revision 5. This requires a [strategy for tagging](https://github.com/18F/fedramp-automation/issues/615) target revisions, or managing the distinction between revisions.

[Add rev 5 to the web documentation](https://github.com/GSA/fedramp-automation/issues/385)

Additionally, update the OSCAL guides for rev 5.

### FedRAMP vs non-FedRAMP schematron validations

Relevant issue: [Create FedRAMP/non-FedRAMP split](https://github.com/18F/fedramp-automation/issues/477)

To enable a future split, FedRAMP-specific validation rules have been tagged with `fedramp:specific="true"`. Future work should consider how/whether NIST RMF and  Fedramp-specific rules should be modularized separately.

### Refactor common schematron validations

Relevant issue: [Refactor common schematron validations](https://github.com/18F/fedramp-automation/issues/501)

### SchXSLT

Relevant issue: [Spike: consider usage of SchXslt](https://github.com/18F/fedramp-automation/issues/529)

Due to lack of maintenance of the [currently-utilized Schematron implementation](https://github.com/schematron/schematron), consider use of SchXSLT for future growth and maintainability

### Address FedRAMP documentation deficiencies

At the time of writing, the remaining [SAP](https://github.com/18F/fedramp-automation/issues?q=is%3Aopen+is%3Aissue+label%3A%22o%3A+sap%22) and [SAR](https://github.com/18F/fedramp-automation/issues?q=is%3Aopen+is%3Aissue+label%3A%22o%3A+sar%22) Github issues are blocked by [various FedRAMP Automation Guide issues](https://github.com/GSA/fedramp-automation-guides/issues).

### Modularity of XSpec instances

Pull out contexts that are duplicative to reduce code length and complexity, perhaps use external context files.

### Multi-document validation rules

[Relevant ADR](https://github.com/GSA/fedramp-automation/blob/master/src/validations/docs/adr/0009-multi-document-rules.md)

## Policy Considerations

### FedRAMP Package

#### Submission structure

The structure of a complete FedRAMP OSCAL package is in need of definition. Such a definition would include:

* Required files
* Naming conventions
* Method of defining metadata, such as a manifest document

#### Document validation process

In addition to the application of ASAP validation rules, the multi-step validation process needs to be defined and documented in the official guides. Such a process is not complicated, and is generally agreed upon:

* Validate XML schema on all documents
* Validate each document
* Validate cross-document rules (unimplemented)
* Report on any validation errors

## Technical Debt

* Existing Guide instructions are questionable in many cases. These will need to be examined once the new guide is made available. (Rev 4 and Rev 5)
