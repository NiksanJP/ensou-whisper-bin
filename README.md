# ensou-whisper-bin

Self-contained static whisper.cpp CLI binaries for the [Ensou] video app.

Built with `-DBUILD_SHARED_LIBS=OFF -DGGML_OPENMP=OFF -DGGML_METAL_EMBED_LIBRARY=ON` so the
binary links only macOS system frameworks (no Homebrew dylibs). Downloaded by the app on
first transcription. See release `v1`.
