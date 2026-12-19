# JSenML Facade

SenML representations of JSenML for Java 8+: one module per content type - JSON and CBOR - and pluggable backends
discovered via `java.util.ServiceLoader`. The modules have no serialization dependencies; a backend implements the
codecs.

> These pages live in the [`docs/`][docs-folder] folder of the repository and are published to the wiki on every push
> to `main`. Edit them there - changes made directly in the wiki are overwritten on the next publish.

## Contents

*   [Codecs and Backends](./Codecs-and-Backends) - entry points, backend selection, own mappers.
*   [Representations](./Representations) - JSON and CBOR on the wire.
*   [Writing a Backend](./Writing-a-Backend) - provider SPI and shared contract tests.
*   [Development](./Development) - building, conventions, CI, releasing and these docs.

## At a glance

*   **Java:** 8+ (multi-release JAR), JPMS modules on 9+, JSpecify nullness annotations
*   **Representations:** `application/senml+json`, `application/senml+cbor`
*   **License:** Apache 2.0

[docs-folder]: https://github.com/jsenml/jsenml-facade/tree/main/docs
