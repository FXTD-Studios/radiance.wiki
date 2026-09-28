# Examples

This page contains short, copyable examples and workflows to get you started.

Basic inference CLI
- Run a single-image inference:
  python run_inference.py --config configs/default.yaml --input examples/input.png --output out/result.png --seed 42 --steps 50

Example pipeline (script snippet)
```python
# example_pipeline.py (concept)
from radiance.pipeline import Pipeline
p = Pipeline(model="checkpoints/my_model.ckpt", device="cuda")
p.load_image("examples/input.png")
p.set_params(steps=60, guidance=7.5, precision="fp32")
out = p.run()
out.save("out/result.png")