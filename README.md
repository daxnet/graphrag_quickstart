# GraphRAG Quick Start

Sync Python package:

```bash
$ uv sync
```

Start virtual environment:

```bash
# Windows
.venv\Scripts\Activate

# Linux
source .venv/bin/activate
```

Put your text files under `/input` folder, and modify the `settings.yaml` based on your requirement.

Then:

```bash
$ graphrag index
```

Files will be generated under `/output` folder.

Example entities, relationships and communities files for _Dream of the Red Chamber_ are under `/example` folder.

To start a new GraphRAG project, follow the instructions here: https://microsoft.github.io/graphrag/get_started/.

