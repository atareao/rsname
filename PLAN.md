# PLAN-001: Migrar rsname a musl-only (Alpine)

## Objetivo
Hacer que `rsname` se construya y distribuya **únicamente** como binario estático musl (`x86_64-unknown-linux-musl`), compatible con Alpine Linux, eliminando la dependencia implícita de glibc en la configuración del proyecto.

## Contexto (estado actual)
- La app es una TUI Rust (`crossterm`, `ratatui`, `regex`, `walkdir`) — dependencias compatibles con musl.
- `.github/workflows/release.yml` ya compila para `x86_64-unknown-linux-musl` con `+crt-static` (OK).
- `.github/workflows/rust.yml` (CI) compila/testea con el target por defecto (gnu en ubuntu-latest) — **no valida musl**.
- No existe `.cargo/config.toml`.
- `README.md` anuncia plataforma "Linux | Windows | macOS" y no documenta Alpine/musl.
- `justfile` no tiene receta de build musl.

## Decisiones
- Target único soportado: `x86_64-unknown-linux-musl`.
- Binario estático (`crt-static`) para ejecución directa en Alpine.
- CI valida el mismo target que release.

## Mapa de cambios (archivos)
- `.cargo/config.toml` (NUEVO): default target musl + rustflags crt-static.
- `.github/workflows/rust.yml` (MODIFICAR): instalar musl-tools, añadir target musl, build+test con `--target x86_64-unknown-linux-musl`.
- `.github/workflows/release.yml` (REVISAR/MANTENER): ya es musl-only; mantener coherencia explícita.
- `justfile` (MODIFICAR): recetas `build`, `test`, `install` alineadas a musl.
- `README.md` (MODIFICAR): reflejar musl-only/Alpine, instrucciones de instalación en Alpine y build local con musl target; actualizar badge de plataforma.
- `Cargo.toml` (SIN CAMBIO funcional).

## Tareas (atómicas)

### T1 — Configuración cargo por defecto a musl
- Crear `.cargo/config.toml` con:
  - `[build] target = "x86_64-unknown-linux-musl"`
  - `[target.x86_64-unknown-linux-musl] rustflags = ["-C", "target-feature=+crt-static"]`
- **Criterio de aceptación:** `cargo build` usa musl por defecto; el binario resultante es estático.

### T2 — CI en musl
- Actualizar `.github/workflows/rust.yml` para:
  - `actions/checkout@v4`
  - toolchain stable con target `x86_64-unknown-linux-musl`
  - `sudo apt-get update && sudo apt-get install -y musl-tools`
  - `cargo build --verbose --target x86_64-unknown-linux-musl`
  - `cargo test --verbose --target x86_64-unknown-linux-musl`
- **Criterio de aceptación:** CI compila y pasa tests en target musl.

### T3 — Alinear release workflow
- Revisar `.github/workflows/release.yml` para coherencia con musl-only (ya lo es). Mantener target/flags explícitos para claridad.
- **Criterio de aceptación:** release sigue produciendo binario musl estático (`rsname-linux-x86_64`).

### T4 — Justfile para musl
- Añadir/ajustar recetas:
  - `build`: `cargo build --release --target x86_64-unknown-linux-musl`
  - `test`: `cargo test --target x86_64-unknown-linux-musl`
  - `install`: `cargo install --path . --target x86_64-unknown-linux-musl`
- **Criterio de aceptación:** `just build` y `just test` operan sobre musl.

### T5 — README Alpine/musl
- Actualizar badge de plataforma a Linux (musl/Alpine).
- Añadir sección "Alpine Linux / musl" con:
  - Descarga del binario estático desde Releases (funciona directo en Alpine).
  - Build local: `rustup target add x86_64-unknown-linux-musl` + `apk add musl-dev` (Alpine) / `musl-tools` (Debian/Ubuntu) + `cargo build --release`.
- Aclarar que el binario distribuido es estático musl.
- **Criterio de aceptación:** README describe claramente el uso en Alpine.

## Verificación
- `cargo test --target x86_64-unknown-linux-musl` pasa.
- `cargo build --release --target x86_64-unknown-linux-musl` genera binario.
- `file` muestra enlazado estáticamente / musl.
- Workflows YAML coherentes (mismo target que release).

## Fuera de alcance
- Otros targets (aarch64 musl, glibc, Windows, macOS) — excluido por "solo musl".
- Cambios de lógica de la aplicación Rust.
- Packaging APKBUILD oficial de Alpine (seguimiento futuro).

## Riesgos / notas
- Compilar localmente requiere `musl-tools` (Debian/Ubuntu) o `musl-dev` (Alpine) y el target rustup instalado.
- Las dependencias son puras Rust (sin C), riesgo bajo en musl.
- Forzar target por defecto en `.cargo/config.toml` afecta a todos los `cargo` en el repo (intencionado).