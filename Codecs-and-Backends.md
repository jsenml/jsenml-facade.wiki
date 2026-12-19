# Codecs and Backends

Each SenML representation has its own module with its own codec type, provider SPI and entry point. Backend modules
implement the codecs on top of a serialization library and are discovered with `java.util.ServiceLoader`.

## Entry points

Static methods for the common cases, using the default codec of the representation:

*   **JSON** (`jsenml-json`, `SenmlJson`): `toJson(pack)`, `toJson(pack, OutputStream)`, `toJsonBytes(pack)`,
    `fromJson(String)`, `fromJson(byte[])`, `fromJson(InputStream)`.
*   **CBOR** (`jsenml-cbor`, `SenmlCbor`): `toCbor(pack)`, `toCbor(pack, OutputStream)`, `fromCbor(byte[])`,
    `fromCbor(InputStream)`.

JSON streams are UTF-8.

If no backend of the representation is on the classpath, they throw `SenmlException` naming the modules to add.
Encoding and decoding failures throw `SenmlCodecException`.

## Codecs

`SenmlJson.jsonCodec()` and `SenmlCbor.cborCodec()` return the default codec, for streams and
repeated use. Codecs are thread-safe; keep one and reuse it.

*   `SenmlJsonCodec`: `encode(pack)` to `String`, `encode(pack, Writer)`, `encode(pack, OutputStream)`,
    `encodeToBytes(pack)`, `decode(String)`, `decode(Reader)`, `decode(InputStream)`, `decode(byte[])`.
*   `SenmlCborCodec`: `encode(pack)` to `byte[]`, `encode(pack, OutputStream)`, `decode(byte[])`, `decode(InputStream)`.

```java
SenmlJsonCodec codec = SenmlJson.jsonCodec();

try (Reader reader = Files.newBufferedReader(path)) {
    SenmlPack pack = codec.decode(reader);
}
```

Every codec type declares its media type as `MEDIA_TYPE` (`application/senml+json`, `application/senml+cbor`), e.g. for
HTTP content negotiation.

## Backend selection

Every backend registers a provider with a name and a priority. When several backends of a representation are on the
classpath, the one with the highest priority is the default, ties are broken by name. Select a backend explicitly by
its name:

```java
SenmlJsonCodec defaultJsonCodec = SenmlJson.jsonCodec();
SenmlCborCodec defaultCborCodec = SenmlCbor.cborCodec();

SenmlJsonCodec jacksonJsonCodec = SenmlJson.jsonCodec("jackson");
SenmlCborCodec jacksonCborCodec = SenmlCbor.cborCodec("jackson");
```

An unknown name throws `SenmlException`.

Backends can create a codec of their library's own configured instance (e.g. a mapper) without modifying it, see the
documentation of each backend.
