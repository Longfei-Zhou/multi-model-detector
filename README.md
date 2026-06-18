We implemented an open-source Python module exposes a minimal, slicer-agnostic API.
Errors are raised if name is not found. 
The parser tolerates mixed encodings, missing layer tags, and both Klipper and Cura/QIDI marker styles. 
The accounting respects M82/M83, G92, M221, M200, and tool changes. 
Because we accumulate commanded length, results align closely (within typical 1–3%) with slicer material reports and 𝐸-axis integration.
When a file lacks any object markers, per-object accounting is undefined. 
Support material, skirt/brim, and purge towers are included only if the slicer emits object markers for them; 
otherwise they can be treated as job-level overhead. 
If firmware or host cancels objects at run time, the toolkit still reflects the original planned G-code (useful for counterfactual analysis).
