# Model weights directory

**This repository contains no model weights. Supply your own `.pt` file.**

```
models/best.pt     <- your own weight file (not shipped with this repository)
```

The class names belong to the model, not to the application: they are read from `model.names` and are
visible on the home page's model panel, or through `/api/model/info`.

---

To use a different weight, drop the new `.pt` file into this directory, for example:

```
models/best.pt
```

Notes:

1. At startup the application scans this directory and uses **the first `.pt` file it finds**.
2. With several `.pt` files, or to keep weights elsewhere, do either of the following:
   - create `config.yaml` in the project root:
     ```yaml
     model_path: models/best.pt
     ```
   - or set a path **relative to the project root** (Windows CMD):
     ```
     set MODEL_PATH=models\best.pt
     ```
     (PowerShell: `$env:MODEL_PATH="models\best.pt"`)
3. Class names come from the model itself (`model.names`); they never need to be entered by hand and
   are not hard-coded anywhere.
4. No restart is required after swapping a weight: call `POST /api/model/reload`, or restart the
   service.
