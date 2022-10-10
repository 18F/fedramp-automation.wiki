This document will outline future work, with links to relevant Github issues:

- technical decisions to be made
  * [Rev4 to Rev5](https://github.com/18F/fedramp-automation/issues/481) validation considerations
  * [FedRAMP vs non-FedRAMP schematron validations](https://github.com/18F/fedramp-automation/issues/477). - provide for NIST only validations (not that many due to most being handled by OSCAL Schema validation)
  * [Refactor common schematron validations](https://github.com/18F/fedramp-automation/issues/501)
  * [Consider use of SchXSLT for future growth and maintainability.](https://github.com/18F/fedramp-automation/issues/529)
  * Remaining SAP and SAR issues based on Guide sections (in backlog) - require feedback from FedRAMP Automation Guide update work.
  * Modularity of XSpec instances - pull out contexts that are duplicative to reduce code length and complexity, perhaps use external context files.
  * multi-document validation rules - [relevant ADR](https://github.com/GSA/fedramp-automation/blob/master/src/validations/docs/adr/0009-multi-document-rules.md)
- policy considerations - 
  * Define what a complete FedRAMP OSCAL ATO package is, how it is structured, files required, etc,
  * Expectations on OSCAL deliverable documents - 
    * well-formed and valid OSCAL XML required before submission?  
    * Having run against online tool, with X number of errors, prior to submission?
- technical debt
  * Existing Guide instructions are questionable in many cases.  These will need to be examined once the new guide is made available. (Rev 4)
