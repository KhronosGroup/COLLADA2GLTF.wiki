# Converter Limitations
### Propagating IDs from COLLADA
* Animations are combined if they target the same node, so new IDs are generated. Sampler IDs however are propagated.
* Scene IDs can't be propagated due to bug/missing feature in OpenCOLLADA.