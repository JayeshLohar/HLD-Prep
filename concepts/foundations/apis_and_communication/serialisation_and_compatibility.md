# Serialisation and compatibility

<!--
Covers:
- Serialisation formats: JSON, XML, Protobuf, Avro, Thrift, MessagePack
- Backward and forward compatibility, schema evolution
-->

## Serialisation formats

* **JSON (JavaScript Object Notation):** Human-readable text format using key-value objects and arrays. Ubiquitous for public REST/web APIs and configs, easy to inspect/debug, but verbose (repeats field names) and lacks native schema enforcement or rich primitive types (e.g., no native 64-bit integer/decimal/date distinction without conventions or JSON Schema).
* **XML (eXtensible Markup Language):** Verbose tag-based markup supporting attributes, namespaces, and strict validation via XSD/DTD. Heavy on payload size and parsing overhead; still encountered in SOAP, enterprise/B2B integrations, and document/config formats.
* **Protocol Buffers (Protobuf):** Schema-first binary format (`.proto`) developed at Google. Encodes fields using numeric **field tags (IDs)** + wire-type/value encodings (e.g., varints), omitting field names on the wire for compact payloads, fast parsing, and strong cross-language code generation.
* **Apache Avro:** Schema-first binary (or JSON-encoded) format widely used in data lakes and event/messaging pipelines. **Does not embed field names or tags in every binary record**—instead, the writer schema is paired with the reader schema (or looked up via a schema registry ID), making payloads very compact and well-suited for dynamic/schema-driven data pipelines.
* **Apache Thrift:** Schema-first RPC framework and binary/compact serialization format (`.thrift` IDL) originating at Facebook/Apache. Supports multiple transport layers and protocols (e.g., TBinaryProtocol, TCompactProtocol) with generated code across many languages.
* **MessagePack:** Binary serialization format that mirrors the **JSON data model** (maps, arrays, strings, numbers, booleans, binary) without requiring a pre-compiled schema. Smaller and faster to parse than JSON while staying schemaless/flexible.

| Format | Wire Style | Schema / IDL | Key Strength & Typical Use |
| :--- | :--- | :--- | :--- |
| **JSON** | Text | Optional (JSON Schema) | Universal readability, web/public APIs, simple debugging |
| **XML** | Text (markup) | Optional (XSD/DTD) | Strict document/enterprise contracts (SOAP, legacy B2B) |
| **Protobuf** | Binary (tagged fields) | Required (`.proto`) | Low-latency RPC (gRPC), compact payloads, strong typing |
| **Avro** | Binary (schema-resolved) | Required (Avro JSON schema) | Compact records + schema evolution in data/lake pipelines |
| **Thrift** | Binary / Compact | Required (`.thrift`) | Multi-language RPC & serialization with selectable protocols |
| **MessagePack** | Binary (JSON-like) | None (schemaless) | Drop-in compact binary alternative to JSON payloads |

<div align="center">
  <img src="diagrams/serialisation_formats.svg" width="1000" />
</div>

<br>

---

## Backward and forward compatibility, schema evolution

* **Backward Compatibility (New schema reads old data):** A consumer/reader using an **updated (newer)** schema can successfully deserialize and process data produced by a **previous (older)** schema (e.g., tolerating missing optional fields via default values).
* **Forward Compatibility (Old schema reads new data):** A consumer/reader using an **older** schema can still deserialize and process data produced by a **newer** schema (e.g., safely ignoring newly added unknown fields without crashing).
* **Full Compatibility:** Both backward and forward compatible simultaneously—allowing rolling upgrades of producers and consumers in either order.
* **Schema Evolution Rules & Pitfalls:**
  * **Safe changes (when done carefully):** Adding a new optional/nullable field (with a sensible default in readers/downstream logic).
  * **Unsafe / breaking changes:** Renaming fields if the format ties identity to field names (e.g., JSON/Avro without aliases), reusing a removed field tag/ID in Protobuf/Thrift, changing a field's type incompatibly (e.g., string to integer), or removing a required field when old/new producers/consumers coexist.
  * **Schema Registry & Governance:** In distributed event/ELT systems, a central schema registry enforces compatibility checks (backward, forward, full, or transitive modes) before producers publish new schemas.

<div align="center">
  <img src="diagrams/compatibility_schema_evolution.svg" width="1000" />
</div>