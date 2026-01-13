# Agent Guidelines for Nix C++ Project

This document outlines the build, lint, test commands, and code style guidelines for agentic coding in this repository.

## 1. Build, Lint, and Test Commands

*   **Build:** `nix build`
*   **Run Executable:** `nix run .#zero-to-nix-cpp`
*   **Lint (Formatting):** `clang-format -i <file>` (Apply before committing.)
*   **Lint (Static Analysis):** `clang-tidy <file>` (Address all warnings/errors.)
*   **Test:** No explicit tests configured. If CTest is integrated, use `nix develop -c ctest`. Manually verify functionality when no tests exist.

## 2. Code Style Guidelines (C++)

*   **Formatting:** Adhere to `clang-format` (LLVM/Google style preferred).
*   **Naming:**
    *   Variables/Functions: `camelCase`
    *   Classes/Structs: `PascalCase`
    *   Macros: `SCREAMING_SNAKE_CASE`
*   **Includes:** Order as: related header, C system headers, C++ standard library headers, other libraries, project-specific headers.
*   **Types:** Prefer `auto` for clarity. Ensure `const` correctness.
*   **Error Handling:** Utilize exceptions for exceptional circumstances. Prefer smart pointers for resource management.
