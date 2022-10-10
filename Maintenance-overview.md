Long-term maintenance of the validation framework consists of the following items.

## Rule development

Rules are written in [Schematron](https://www.schematron.com/) with test coverage in [XSpec](https://github.com/xspec/xspec).

The rule-writing process is outlined here: [src/validations/CONTRIBUTING.md](https://github.com/GSA/fedramp-automation/blob/master/src/validations/CONTRIBUTING.md)

## Web documentation

The web-based documentation does not require active development, but dependencies may periodically need to be updated if vulnerabilities are flagged. The project team is available to collaborate on integration of documentation with other FedRAMP efforts, but in the absence of that, the documentation will be bundled with each [validation framework release](https://github.com/GSA/fedramp-automation/releases).

## Release management

The validation framework is versioned using the strategy described in the [release and versioning](https://github.com/GSA/fedramp-automation/blob/master/documents/adr/0002-git-release-version-strategy.md) Architectural Decision Record (ADR). After determining the appropriate version identifier, a release may be produced via the [Github "new release" interface](https://github.com/GSA/fedramp-automation/releases/new).
