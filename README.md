<span style="font-size: 20px; font-weight: bold;">**Disclaimer**: The MCP server is still in development and should not be used at this time.</span>

# UniProt MCP Server

A Python-based server that provides tools to interact with the UniProt database using the Model Context Protocol (MCP) architecture.

> **⚠️ DISCLAIMER: This project remains in a development and experimental phase. All features, APIs, and documentation may evolve and change without advance warning. ⚠️**

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tools](#tools)
- [Prompts](#prompts)
- [Resources](#resources)
- [Connect to the Hosted MCP Server](#connect-to-the-hosted-mcp-server)
- [Running MCP Server Using Docker](#running-mcp-server-using-docker)
- [Tech Stack](#tech-stack)
- [Local Development](#local-development-and-running-without-docker)
- [Architecture](#architecture)
- [External APIs](#external-apis)
- [Authors](#authors)
- [License](#license)

## Overview

An MCP server implementation for retrieving comprehensive protein information from the **UniProt**.

## Features

### 1. **UniProt Search**
Search the UniProt database with customisable filters like function, organism, gene name, and review status.

### 2. **Orthology Queries**
Find orthologs proteins across species by providing a UniProtKB accession.

### 3. **Paralogy Queries**
Find paralogs proteins across species by providing a UniProtKB accession.

### 4. **Fetch UniProt Entry by Accession(s)**
Retrieve detailed UniProt entries using one or more UniProtKB accessions.

### 5. **EC Number Replacement Prompt**
Replace EC numbers in protein search results with descriptions from an enzyme data file.

### 6. **Enzyme Data Access**
Access enzyme data from a local database, mapping EC numbers to enzyme descriptions and integrating them with protein search results.

---

## Tools

### `search_uniprot`
- **Description**: Search the UniProt database with optional filters (e.g., function, organism, gene name, etc.).
- **Parameters**:
  - `function_query`: Concise protein function (e.g., "kinase").
  - `organism_id`: Taxonomy ID (e.g., 9606 for human).
  - `size`: Number of results to return.
  - `gene_name`: Gene name for query (partial or exact match).
  - `gene_exact`: Exact match for gene name.
  - `reviewed`: Filter by review status (True/False/None).

---

### `orthology_query`
- **Description**: Retrieve orthologs for a given UniProtKB accession across different species using the Alliance Genome API.
- **Parameters**:
  - `accession`: UniProtKB accession for the protein.

---

### `fetch_uniprot_entry_by_accession`
- **Description**: Retrieve UniProt entries using one or more UniProtKB accessions.
- **Parameters**:
  - `accession`: One or more UniProtKB accessions (comma-separated).

---

### `paralogy_query`
- **Description**: Find paralogous proteins for a given UniProtKB accession across different species using the Alliance Genome API.
- **Parameters**:
  - `accession`: UniProtKB accession for the protein.

---
## Prompts

### `summary`
- **Description**: This prompt searches UniProt with the provided fields and replaces EC numbers with corresponding descriptions from a local enzyme data file. If an EC number is not found, the response will include "Information not available."
- **Output**: Displays the results in a table format, such as:
Protein Accession: accession -----> EC: ec description

---

## Resources

### `enzyme_dat`
- **Description**: Provides access to the **enzyme.dat** file, which maps EC numbers to enzyme descriptions. This resource is used to replace EC numbers with their corresponding descriptions in protein search results.
- **URI**: `resource://enzymedat`
- **MIME Type**: `application/json`
- **Output**: A JSON object mapping EC numbers to enzyme descriptions.
- **Usage**: This resource loads the **enzyme.dat** file, reads its content, and returns a mapping of EC numbers (as keys) to enzyme descriptions (as values).

## Connect to the Hosted MCP Server

The UniProt MCP server is available at [`https://rest.uniprot.org/mcp`](https://rest.uniprot.org/mcp). For Claude Desktop, add this entry to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "uniprot-mcp": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://rest.uniprot.org/mcp"]
    }
  }
}
```

---

## Running MCP Server Using Docker

You can run the server using the official Docker image:

1. **Pull the latest Docker image from GitHub Container Registry:**
   ```bash
   docker pull ghcr.io/ebi-uniprot/uniprot-mcp-server:latest 
   ```

2. **Run the Docker container and expose port 8000 on the host machine:**
    ```bash
   docker run -p 8000:8000 ghcr.io/ebi-uniprot/uniprot-mcp-server:latest
   ```
---

3. **Connect Your LLM Client:**

- Point your LLM client to the MCP server URL:  `http://<server-address>:8000/mcp`

Use `localhost` if on the same machine, or the server’s network IP otherwise.  

4. **Test the Connection**

- Verify the client can reach the server.  
- Once successful, you can start sending queries.

---

## Tech Stack

- **Python**: Core programming language
- **uv**: Package manager
- **FastMCP**: Framework for building Model Context Protocol servers
- **Pydantic**: Data validation and settings management
- **Requests**: HTTP library for API interactions
- **CSV**: Module for handling tabular data
---

## Local Development and Running (Without Docker)

### Set up
1. Clone the repository:
   ```bash
   git clone https://github.com/ebi-uniprot/uniprot-mcp-server.git
   cd uniprot-mcp-server
   ```

2. Create the project environment and install the locked dependencies:
   ```bash
   uv sync --locked
   ```

3. Run tests:
   ```bash
   PYTHONPATH=src uv run --locked pytest -q
   ```
   The integration tests call the UniProt and Alliance Genome APIs, so they require network access.
   
4. Start the server in a terminal using the command in [Starting the Server](#starting-the-server), then configure Claude Desktop to connect to its Streamable HTTP endpoint through `mcp-remote`. Add this entry to `claude_desktop_config.json`:

   ```json
   {
     "mcpServers": {
       "uniprot-mcp": {
         "command": "npx",
         "args": ["-y", "mcp-remote", "http://localhost:8000/mcp"]
       }
     }
   }
   ```

   Claude Desktop launches the bridge locally; keep the server running in the terminal. Restart Claude Desktop after updating its configuration.
   The bridge requires Node.js and npm (`npx`).

5. The enzyme data file is bundled at `src/uniprot/resources/enzyme.dat`.

### Starting the Server

Run the server using:

```bash
PYTHONPATH=src uv run --locked python -m uniprot.tools.server
```

### Starting the MCP Inspector for debugging

Run the MCP Inspector using:

```bash
npx @modelcontextprotocol/inspector
```
---

## Architecture

The project follows the Model Context Protocol (MCP) architecture.

---

## External APIs

- [UniProt REST API](https://rest.uniprot.org)
- [Alliance Genome API](https://www.alliancegenome.org/api)

---

## Authors

- **Shadab Ahmad**
- **Supun Wijerathne**
- **Vishal Joshi**


---
## License

This project is licensed under the Apache License, Version 2.0 - see the [LICENSE](https://github.com/ebi-uniprot/uniprot-mcp-server/blob/main/LICENSE) file for details.

---
