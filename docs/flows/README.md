# Excalidraw Flow Diagrams — `bilal-micro`

This folder contains editable Excalidraw v2 diagrams that explain how the `bilal-micro` GitHub profile routes visitors from a skill or goal to a verified public repository.

## Diagram Index

| File | Purpose | Open With | Source References |
| :--- | :--- | :--- | :--- |
| [`01_repo_reference_map.excalidraw`](01_repo_reference_map.excalidraw) | Goal-based reference map: **If you want to see X → what I'm good at → verified public repo** for 11 public repositories (3 Architecture Showcases + 8 flagship engineering repos), plus a pointer to `robot-car-nodemcu` in the README `<details>` block. | Drag into [excalidraw.com](https://excalidraw.com) or open with the VS Code **Excalidraw** extension. | [`README.md`](../../README.md) (`Find What You're Looking For`, `Open-Source Proof`), [`docs/PROJECT_CONTEXT.md`](../PROJECT_CONTEXT.md) (sections 3–4) |

## Visual Conventions

- **Blue (`#1971c2` / `#d0ebff`):** Profile / navigator headers and legend.
- **Purple (`#6741d9` / `#e5dbff`):** Visitor goal and capability nodes.
- **Green (`#2f9e44` / `#d3f9d8`):** Verified public repository nodes.
- **Gray (`#495057` / `#f1f3f5`):** Flow arrows and reference legend.
- All node labels are bound text inside rounded rectangles; all arrows are bound to their source and target nodes.

## Verification

The diagram JSON is validated for:

1. Valid JSON with `type: "excalidraw"` and `version: 2`.
2. Unique element IDs.
3. Non-dangling `containerId`, `startBinding.elementId`, and `endBinding.elementId` references.
4. No overlapping row blocks in the 11-row layout.

```bash
python3 - <<'PY'
import glob, json

for path in sorted(glob.glob("docs/flows/*.excalidraw")):
    doc = json.load(open(path, encoding="utf-8"))
    assert doc["type"] == "excalidraw" and doc["version"] == 2
    elements = doc["elements"]
    ids = [el["id"] for el in elements]
    assert len(ids) == len(set(ids)), f"duplicate IDs in {path}"
    id_set = set(ids)
    for el in elements:
        if el.get("containerId"):
            assert el["containerId"] in id_set, (path, el["id"])
        for binding in ("startBinding", "endBinding"):
            ref = (el.get(binding) or {}).get("elementId")
            if ref:
                assert ref in id_set, (path, el["id"], binding, ref)
    print(f"OK: {path} ({len(elements)} elements)")
PY
```
