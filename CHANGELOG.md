## [4.0.1](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/4.0.0...4.0.1) (2026-12-02)


### Bug Fixes

* **json:** reject objects and arrays used as keys ([43f96c9](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/43f96c9f4fa0174229450805476182273273a34c))

# [4.0.0](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/3.0.3...4.0.0) (2026-09-24)


* chore(deps)!: move to the gravitee orb 5 and parent 23 ([8de5ed0](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/8de5ed01b486c6bfd9dc02d2223ed03be0f71e9e))


### BREAKING CHANGES

* the artifact is now compiled for Java 21, up from Java 17, and
requires a Java 21 runtime or later.

https://gravitee.atlassian.net/browse/BX-403

## [3.0.3](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/3.0.2...3.0.3) (2023-11-22)


### Bug Fixes

* **deps:** update dependency org.json:json to v20231013 ([d9c6f88](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/d9c6f88283afc7600d79c88cad1f4837a4654245))

## [3.0.2](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/3.0.1...3.0.2) (2023-07-26)


### Bug Fixes

* decrease the nested object limit to 100 instead of 1000 ([573864b](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/573864b2288d5be975bef86f3852fc6fc87b071e))

## [3.0.1](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/3.0.0...3.0.1) (2023-07-20)


### Bug Fixes

* update policy description ([a66bf02](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/a66bf02a8c02a818d47cf7834db9b732cced70af))

# [3.0.0](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/2.2.0...3.0.0) (2023-07-18)


### Bug Fixes

* bump dependencies versions ([b19b834](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/b19b834e1affa9720c0aed2d90aaae316ea3798f))


### chore

* **deps:** update gravitee-parent ([30e96ce](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/30e96ce39b513d2235ef847b88b203dfff278565))


### BREAKING CHANGES

* **deps:** require Java17
* use apim version 4

# [3.0.0-alpha.1](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/2.2.0...3.0.0-alpha.1) (2023-06-29)


### Bug Fixes

* bump dependencies versions ([b19b834](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/b19b834e1affa9720c0aed2d90aaae316ea3798f))


### BREAKING CHANGES

* use apim version 4

# [2.2.0](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/2.1.4...2.2.0) (2023-06-27)


### Features

* clean json-schema ([5112d78](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/5112d7815afa089f12ba07d0d58c761318403e42))

## [2.1.4](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/2.1.3...2.1.4) (2023-05-30)


### Bug Fixes

* bump `json` to `20230227` ([8e51fc8](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/8e51fc8bd69916ad5dd375b0f50a87fdfe649ad8))

## [2.1.3](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/2.1.2...2.1.3) (2023-05-29)


### Bug Fixes

* rename execution phase properties in manifest ([6334d3a](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/6334d3afe04eade270125117e638153c76e9ff93))

## [2.1.2](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/2.1.1...2.1.2) (2023-05-17)


### Bug Fixes

* use gravitee config to access mas nested object limit configuraion ([0b8e0f0](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/0b8e0f00b3931b61d9d5b9fc9bafcad0a530bc1d))

## [2.1.1](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/2.1.0...2.1.1) (2023-05-12)


### Bug Fixes

* check depth of embedded object and array ([bef653c](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/bef653cf7d7f8d073803d26908f5309d2210e0ef))

# [2.1.0](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/2.0.0...2.1.0) (2023-03-17)


### Bug Fixes

* **deps:** upgrade gravitee-bom & alpha version ([b224c74](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/b224c747ec56468f0ebc4ca4e823c72b686d04bc))


### Features

* rename 'jupiter' package in 'reactive' ([9970547](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/9970547823f0f9113983023c7340af3a96f739a9))

# [2.1.0-alpha.1](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/2.0.0...2.1.0-alpha.1) (2023-03-13)


### Features

* rename 'jupiter' package in 'reactive' ([fef8bf5](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/fef8bf577ae9cb4d42dc276bf279873e0ccc026a))

# [2.0.0](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/1.2.1...2.0.0) (2022-12-09)


### chore

* bump to rxJava3 ([f433f0b](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/f433f0b9cd6ad8d269da1522c914c9b0aaa2484f))


### BREAKING CHANGES

* rxJava3 required

# [2.0.0-alpha.1](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/1.2.1...2.0.0-alpha.1) (2022-10-20)


### chore

* bump to rxJava3 ([f433f0b](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/f433f0b9cd6ad8d269da1522c914c9b0aaa2484f))


### BREAKING CHANGES

* rxJava3 required

## [1.2.1](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/1.2.0...1.2.1) (2022-10-13)


### Bug Fixes

* interrupt execution chain when json transformation error occurred ([687e65d](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/687e65d262cc69f81dfdd5cae06d9c2e2b896d26))

# [1.2.0](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/1.1.1...1.2.0) (2022-09-09)


### Features

* message level policy ([06e98b3](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/06e98b3c75abefc85a4783530cfd9066fb566354)), closes [gravitee-io/issues#8403](https://github.com/gravitee-io/issues/issues/8403)

## [1.1.1](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/1.1.0...1.1.1) (2022-04-28)


### Bug Fixes

* use chain for TransformableStream to fail if TransformationException ([a46af8d](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/a46af8d581cccf3c394841193e4a53e0db4b9937))

## [1.0.1](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/1.0.0...1.0.1) (2022-03-04)


### Bug Fixes

* use chain for TransformableStream to fail if TransformationException ([a46af8d](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/a46af8d581cccf3c394841193e4a53e0db4b9937))

# [[secure]](https://github.com/gravitee-io/gravitee-policy-json-xml/compare/1.0.0...[secure]) (2022-01-24)


### Features

* **headers:** Internal rework and introduce HTTP Headers API ([#4](https://github.com/gravitee-io/gravitee-policy-json-xml/issues/4)) ([45be7cb](https://github.com/gravitee-io/gravitee-policy-json-xml/commit/45be7cb3103b127e61bea174efd4c5f42ff2e025)), closes [gravitee-io/issues#6772](https://github.com/gravitee-io/issues/issues/6772)
