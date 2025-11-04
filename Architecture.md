# Core Components

## 1. Kernel Manager

At the heart of Zasper lies the Kernel Manager, a Go implementation that speaks to Jupyter-compatible kernels over ZeroMQ.
It is responsible for:

* Launching and tracking kernel processes
* Forwarding execution requests and outputs
* Managing session lifecycles and heartbeats

Unlike traditional Jupyter servers, Zasper’s Kernel Manager is designed to run statelessly, with session metadata stored externally. This makes it suitable for horizontal scaling or embedding inside larger systems (e.g., developer sandboxes).

## 2. Notebook Engine

The Notebook Engine provides a schema-aware abstraction over the [Jupyter Notebook v4.5 format](https://nbformat.readthedocs.io/en/latest/format_description.html)
.
It maps JSON structures to Go structs, such as:

```
type Notebook struct {
    Cells     []NotebookCell `json:"cells"`
    Metadata  Metadata       `json:"metadata"`
    NbFormat  int            `json:"nbformat"`
    NbFormatMinor int        `json:"nbformat_minor"`
}
```

This allows Zasper to load, modify, and serialize notebooks programmatically, a foundational capability for notebook versioning, diffing, or content APIs.

## 3. Content API

The Content API provides CRUD operations for notebooks, directories, and associated assets.
Originally, it stored notebooks on disk, but later versions added object storage abstraction (e.g., via MinIO or AWS S3) for durability and scalability.

This API underpins features like:

* File/ Notebook save
* Kernel

# Session Manager

# Terminal Manager

