### The Concept

MyPoio is a declarative, annotation-driven library for mapping Excel files to Java POJOs. It serves as a high-level abstraction layer over Apache POI, designed to eliminate boilerplate code and enforce data integrity at the ingestion point.

While Apache POI provides powerful low-level access to document structures (`Workbooks`, `Sheets`, `Rows`), using it directly often leads to verbose, imperative code that is prone to `NullPointerException`, resource leaks, and difficult maintenance. MyPoio solves this by adopting a binding-first approach, similar to how Jackson handles JSON or Hibernate handles JDBC.

### Architecture Overview

**MyPoio** was designed with low coupling in mind. The core engine doesn't care how the Excel is read; it focuses on the mapping and validation logic.

- **Extraction Layer:** Handles the physical file (Default: Apache POI).
- **Binding Layer:** Uses reflection and metadata to map cells to fields.
- **Validation Engine:** A modular system inspired by Jakarta Validation that checks constraints row by row.
- **Pipeline API:** An event-driven approach for processing data in chunks, ideal for high-performance ETL tasks.

### Memory Model & Excel Engines

MyPoio is core is engine-agnostic and processes data incrementally at the row level. It does not require the full dataset to be held in memory as part of its internal design. The effective memory usage, however, is defined by the selected Excel engine. The default implementation, based on `Apache POI`, loads the entire `workbook` into memory, which is consistent with POI’s object model, this implementation is appropriate for small to medium-sized files and prioritizes correctness and broad format support.

For scenarios that require lower memory consumption or true streaming behavior, alternative engines (such as `FastExcel`) can be integrated through the `ExcelSource` contract, without changes to the binding, validation, or pipeline layers.
