# ColonyCatcher web

A web page that counts fungal colonies on photos of agar plates and suggests a
genus for each colony: **https://ndrshfflr.github.io/colonycatcher-web/**

Everything runs in your browser with [ONNX Runtime Web](https://onnxruntime.ai)
1.20.1 (MIT licence; `ort-wasm-simd-threaded.wasm` is its unmodified runtime).
Photos are never uploaded. The page needs the two ColonyCatcher model files
(`colonycatcher-detector.onnx` plus `colonycatcher-classifier.onnx` for genus, or `colonycatcher-classifier-species.onnx`, which adds *Aspergillus fumigatus*), which are
not published.

Genus suggestions are a decision aid. Confirm identifications by microscopy.

MIT licence, see [LICENSE](LICENSE).
