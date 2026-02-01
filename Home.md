# The Concept

MyPoio is a declarative, annotation-driven library for mapping Excel files to Java POJOs. It serves as a high-level abstraction layer over Apache POI, designed to eliminate boilerplate code and enforce data integrity at the ingestion point.

While Apache POI provides powerful low-level access to document structures (`Workbooks`, `Sheets`, `Rows`), using it directly often leads to verbose, imperative code that is prone to `NullPointerException`, resource leaks, and difficult maintenance. MyPoio solves this by adopting a binding-first approach, similar to how Jackson handles JSON or Hibernate handles JDBC.

The name is a portmanteau of Apache POI and the slang "Poio" (derived from Pollo - Chicken). The name is a portmanteau of Apache POI and the slang "Poio" (derived from Pollo - Chicken). Technical trivia: Just as handling raw chicken requires careful preparation, handling "raw" POI implementation details requires strict resource management to prevent code issues (memory leaks and unvalidated data). MyPoio abstracts this "raw" complexity, delivering safe, sanitized objects.

# Architecture Overview

**MyPoio** was designed with low coupling in mind. The core engine doesn't care how the Excel is read; it focuses on the mapping and validation logic.

- **Extraction Layer:** Handles the physical file (Default: Apache POI).
- **Binding Layer:** Uses reflection and metadata to map cells to fields.
- **Validation Engine:** A modular system inspired by Jakarta Validation that checks constraints row by row.
- **Pipeline API:** An event-driven approach for processing data in chunks, ideal for high-performance ETL tasks.