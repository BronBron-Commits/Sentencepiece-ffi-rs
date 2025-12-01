# sentencepiece-ffi-rs

A minimal, clean Rust FFI wrapper around the official Google SentencePiece C++ library.

This project demonstrates:
- A safe Rust Tokenizer struct
- A C++ bridge implemented in `cpp/sentencepiece_bridge.cpp`
- A `build.rs` that compiles and links libsentencepiece automatically

