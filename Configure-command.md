# `./configure --prefix=/usr --enable-debug CFLAGS='-g -O0'` Explained

This command prepares a software project for compilation using `autotools`, with debugging support enabled and optimizations disabled.

---

## 🧰 `./configure`
Runs the configuration script that checks your system environment and generates appropriate `Makefile`s for building the project.

---

## 📦 `--prefix=/usr`
Sets the **installation directory** prefix:

- Default is usually `/usr/local`
- Setting it to `/usr` means:
  - Binaries go to `/usr/bin`
  - Libraries to `/usr/lib`
  - Shared data to `/usr/share`
- Useful when replacing or integrating with system-wide packages

---

## 🐛 `--enable-debug`
Enables **debug support** in the codebase:

- May include additional logging, assertions, or diagnostic output
- Exact behavior depends on the project's `configure.ac` or `Makefile.am`

---

## ⚙️ `CFLAGS='-g -O0'`
Overrides default compiler flags:

- `-g`: Includes debug symbols for use with tools like `gdb` or `lldb`
- `-O0`: Disables all optimizations to make debugging easier
  - Preserves variable names and flow
  - Prevents inlining and reordering

---

## ✅ Summary
This command sets up the build environment for **debugging** by:
- Installing to `/usr`
- Enabling extra debug features
- Compiling with debug symbols
- Disabling compiler optimizations
