# Serialisation and Compatibility

<!--
Covers:
- Serialisation formats: JSON, XML, Protobuf, Avro, Thrift, MessagePack
- Backward and forward compatibility, schema evolution
-->


## Serialisation Formats

### Formats

- **JSON (JavaScript Object Notation):** Human-readable text format using key-value objects and arrays. Widely used for public REST and web APIs and configs with easy inspection and debugging, though verbose because it repeats field names and lacks native schema enforcement or rich primitive types (such as no native 64-bit integer, decimal, or date distinction without conventions or JSON Schema).
- **XML (eXtensible Markup Language):** Verbose tag-based markup supporting attributes, namespaces, and strict validation via XSD or DTD. Heavy on payload size and parsing overhead, yet still seen in SOAP, enterprise or B2B integrations, and document or config formats.
- **Protocol Buffers (Protobuf):** Schema-first binary format (`.proto`) developed at Google. Encodes fields using numeric **field tags (IDs)** plus wire-type and value encodings (such as varints) and omits field names on the wire → compact payloads, fast parsing, and strong cross-language code generation.
- **Apache Avro:** Schema-first binary (or JSON-encoded) format common in data lakes and event or messaging pipelines. Does not embed field names or tags in every binary record → pairs the writer schema with the reader schema (or looks up a schema registry ID), producing very compact payloads suited to dynamic or schema-driven data pipelines.
- **Apache Thrift:** Schema-first RPC framework and binary or compact serialization format (`.thrift` IDL) originating at Facebook and Apache. Supports multiple transport layers and protocols (such as `TBinaryProtocol` or `TCompactProtocol`) with generated code across many languages.
- **MessagePack:** Binary serialization format that mirrors the **JSON data model** (maps, arrays, strings, numbers, booleans, binary) without requiring a pre-compiled schema. Smaller and faster to parse than JSON while staying schemaless and flexible.

### Format Comparison

| Format | Wire Style | Schema / IDL | Key Strength & Typical Use |
| :--- | :--- | :--- | :--- |
| **JSON** | Text | Optional (JSON Schema) | Universal readability, web or public APIs, simple debugging |
| **XML** | Text (markup) | Optional (XSD or DTD) | Strict document or enterprise contracts (SOAP, legacy B2B) |
| **Protobuf** | Binary (tagged fields) | Required (`.proto`) | Low-latency RPC (gRPC), compact payloads, strong typing |
| **Avro** | Binary (schema-resolved) | Required (Avro JSON schema) | Compact records plus schema evolution in data or lake pipelines |
| **Thrift** | Binary / Compact | Required (`.thrift`) | Multi-language RPC and serialization with selectable protocols |
| **MessagePack** | Binary (JSON-like) | None (schemaless) | Drop-in compact binary alternative to JSON payloads |

<div align="center">
  <img src="diagrams/serialisation_formats.svg" width="1000" />
</div>

<br>

---

## Backward and Forward Compatibility, Schema Evolution

### Compatibility Modes

- **Backward Compatibility (New schema reads old data):** A consumer or reader using an **updated (newer)** schema can deserialize and process data produced by a **previous (older)** schema (such as tolerating missing optional fields via default values).
- **Forward Compatibility (Old schema reads new data):** A consumer or reader using an **older** schema can deserialize and process data produced by a **newer** schema (such as safely ignoring newly added unknown fields without crashing).
- **Full Compatibility:** Both backward and forward compatible at the same time → allows rolling upgrades of producers and consumers in either order.

### Schema Evolution Rules and Pitfalls

- **When to use safe evolution:** Add a new optional or nullable field with a sensible default in readers or downstream logic when rolling out changes incrementally.
- **Watch-outs (unsafe or breaking changes):**
  - Renaming fields when a format ties identity to field names (such as JSON or Avro without aliases).
  - Reusing a removed field tag or ID in Protobuf or Thrift.
  - Changing a field's type incompatibly (such as string to integer).
  - Removing a required field while old and new producers or consumers coexist.
- **Schema Registry and Governance:** In distributed event or ELT systems, a central schema registry checks compatibility (backward, forward, full, or transitive modes) before producers publish new schemas.

<div align="center">
  <img src="diagrams/compatibility_schema_evolution.svg" width="1000" />
</div>
