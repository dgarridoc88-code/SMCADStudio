# SMCAD-CAM

CAD/CAM de escritorio para manufactura en México: dibujo 2D/3D, DWG/DXF
nativos, importación/exportación STEP y, en la ruta del producto,
generación de código G para fresadora y torno (Fanuc, Mitsubishi,
Siemens, Haas e ISO genérico; centros de maquinado de 3, 4 y 5 ejes).

SMCAD-CAM es un fork independiente basado en
[OpenCAD Studio](https://github.com/HakanSeven12/OpenCADStudio)
(versión base 2026.53.0, commit `e9d10ab`). No sigue las actualizaciones
del proyecto original; el desarrollo continúa por ruta propia.

## Licencia

Software libre bajo **GPL-3.0-or-later** (ver `LICENSE`). Los avisos de
copyright de los autores originales y de terceros se conservan en
`LICENSE` y `THIRD_PARTY.md`. Al distribuir binarios debe ofrecerse el
código fuente correspondiente bajo la misma licencia.

## Estado del rebrandeo (primer paso, 2026-12-30)

- Nombre de producto **SMCAD-CAM**: ventana, pantalla de inicio (con el
  logotipo), Acerca de, ejecutable (`SMCAD-CAM` / `SMCAD-CAM.exe`),
  instaladores y asociaciones DWG/DXF.
- Icono propio (isotipo) en app, Windows (`.ico`) y macOS (`.icns`).
- Paleta acero del logotipo aplicada a acentos de la interfaz.
- Español y milímetros por defecto.
- Retirados los enlaces y avisos del proyecto original: donación,
  patrocinadores, chequeo de actualizaciones, marketplace de plugins,
  discusiones, videos, wiki y redes. Sin módulos ocultos.
- Identificadores internos (`crates/ocs_*`, variables `OCS_*`, XDATA) se
  conservan por compatibilidad en esta fase.
- El módulo CAM (código G) aún no está implementado; esta versión es el
  CAD rebrandeado.

Detalle completo en `REBRAND-REPORT.md`.

## Compilar

Requiere Rust estable (rustup).

```sh
cargo build --release            # binario: target/release/SMCAD-CAM
```

### macOS

```sh
rustup target add aarch64-apple-darwin
DEVELOPER_ID=- bash packaging/build_macos_signed.sh   # .app + .dmg ad-hoc
```

Para distribución se requiere firma Developer ID y notarización
(`DEVELOPER_ID` y `NOTARY_PROFILE`).

### Windows

```powershell
cargo build --release --target x86_64-pc-windows-msvc
# Instalador MSI (WiX v3): ver packaging/windows/README.md
```

### CI

`.github/workflows/smcad-release.yml` compila y empaqueta macOS
(`.app` + `.dmg`) y Windows (MSI + portable ZIP) en runners de GitHub
Actions al crear un tag `v*` o manualmente (workflow_dispatch).
