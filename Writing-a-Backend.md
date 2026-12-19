# Writing a Backend

A backend implements the codec of one representation on top of a serialization library. Backends live in their own
repositories, one per library, with one module per representation, named `jsenml-<format>-<library>`. They depend on
the published modules of this repository (`jsenml-json`, `jsenml-cbor`).

## Provider

Implement the provider SPI of the representation:

*   `io.github.jsenml.json.spi.SenmlJsonCodecProvider` - creates `SenmlJsonCodec`s;
*   `io.github.jsenml.cbor.spi.SenmlCborCodecProvider` - creates `SenmlCborCodec`s.

Both declare:

*   `getName()` - a unique, stable name used to select the backend, e.g. `"mylib"`;
*   `getPriority()` - the backend with the highest priority is the default, ties broken by name; 0 by default;
*   `create()` - a new codec.

Providers need a public no-arg constructor. Register them for both the class path and the module path:

```text
# src/main/resources/META-INF/services/io.github.jsenml.json.spi.SenmlJsonCodecProvider
io.github.jsenml.json.mylib.MyLibSenmlJsonCodecProvider
```

```java
module io.github.jsenml.json.mylib {
    requires transitive io.github.jsenml.json;

    exports io.github.jsenml.json.mylib;

    provides io.github.jsenml.json.spi.SenmlJsonCodecProvider with
        io.github.jsenml.json.mylib.MyLibSenmlJsonCodecProvider;
}
```

## Codec

*   Codecs must be thread-safe.
*   Encode with the shared text format, so output is identical across backends: labels and number formatting from
    `SenmlTextFormat` (`formatNumber`), base64url of data values from `DataValue.toBase64()`, integer labels from
    `SenmlCborFormat`.
*   Follow the decoding rules of the representation for unknown fields and mandatory extensions, see
    [Representations](./Representations) and the extensions of the model.
*   Throw `SenmlCodecException` for malformed input and I/O failures.
*   Implement every method of the codec. JSON bytes and streams are UTF-8; prefer reading and writing them directly,
    without an intermediate `String`.
*   Offer a constructor taking the library's own configured instance (e.g. a mapper) without modifying it.

## Contract tests

Each format module has shared contract tests in its test sources, built from the
[RFC 8428 examples][rfc-examples] and edge cases. They are not published: copy `AbstractSenmlJsonCodecTest` and
`RfcExamples` into the tests of your backend, extend the abstract test and return your codec:

```java
class MyLibSenmlJsonCodecTest extends AbstractSenmlJsonCodecTest {

    @Override
    protected SenmlJsonCodec codec() {
        return new MyLibSenmlJsonCodec();
    }
}
```

The CBOR counterpart is `AbstractSenmlCborCodecTest`. Add backend-specific tests next to them, but put behavior every
backend shares into the contract tests of this repository; the copies in the backends have to be updated afterwards.

[rfc-examples]: https://github.com/jsenml/jsenml-api/blob/main/src/test/java/io/github/jsenml/RfcExamples.java
