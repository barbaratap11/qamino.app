<p align="center">
  <img src="docs/icono.png" alt="QAmino" width="120">
</p>

<h1 align="center">QAmino</h1>
<p align="center"><b>Tu camino de la HU a Xray</b></p>

<p align="center">
  <a href="https://github.com/barbaratap11/qamino.app/releases/latest"><img src="https://img.shields.io/badge/descargar-v1.1.1-C9A7EB?style=for-the-badge" alt="Descargar"></a>
  <img src="https://img.shields.io/badge/macOS%20·%20Windows%20·%20Linux-F7B6D2?style=for-the-badge" alt="Sistemas">
</p>

QAmino es una app de escritorio para equipos de QA que trabajan con **Jira y Xray Cloud**. Lee una historia
de usuario, propone casos de prueba robustos (pensados como QA manual y como QA automatizadora), los deja en
tu plantilla Excel y, después de que los revisas y confirmas, los publica en Xray con su Test Set, Test Plan y
Test Execution ya asociados.

> 🔒 **Regla de oro:** QAmino solo **lee** las historias de usuario. Nunca las edita ni las modifica en Jira.

## Descargar

Ve a **[Releases](https://github.com/barbaratap11/qamino.app/releases/latest)** y descarga el archivo de tu sistema:

| Sistema | Archivo |
|---|---|
| **macOS** 11 o superior | `QAmino-macOS.zip` |
| **Windows** 10 / 11 | `QAmino-Windows.zip` |
| **Linux** | `QAmino-Linux.tar.gz` |

## Instalar y abrir

La primera vez QAmino se prepara sola en 1 o 2 minutos (necesita internet). Solo requiere **Python 3.9 o
superior**; si no lo tienes, la app te ofrece descargarlo.

**Mac**
1. Descomprime el ZIP y arrastra **QAmino.app** a Aplicaciones o al Escritorio.
2. La primera vez macOS avisará que no puede verificar al desarrollador (la app no viene de la App Store):
   - macOS 14 o anterior: clic derecho sobre QAmino › **Abrir** › **Abrir**.
   - macOS 15 o posterior: intenta abrirla una vez y luego ve a **Ajustes del Sistema › Privacidad y seguridad › Abrir igualmente**.

**Windows**
1. Clic derecho sobre el ZIP › **Propiedades** › marca **Desbloquear** › Aceptar. Luego clic derecho › **Extraer todo**.
2. Doble clic en **Abrir QAmino.bat**. Si aparece *"Windows protegió su PC"*: **Más información › Ejecutar de todas formas**.
3. Si instalas Python, marca **"Add python.exe to PATH"**.
4. Queda un acceso directo **QAmino** en el Escritorio y en el menú Inicio.

**Linux**
```bash
tar -xzf QAmino-Linux.tar.gz
./qamino/qamino.sh
```
En Ubuntu o Debian puede que necesites antes: `sudo apt install python3 python3-venv`.

## Primer uso

Abre **Configuración** y completa solo lo que vayas a usar:

| Dato | Para qué | Dónde se obtiene |
|---|---|---|
| Client ID y Client Secret de Xray | Publicar y asociar tests | Jira › Configuración › Aplicaciones › Xray › API Keys |
| URL, correo y token de Jira | Leer la HU directo desde Jira | id.atlassian.com › Seguridad › Tokens de API |
| API key de Gemini (opcional) | Generar casos automáticamente | La que entregue tu empresa. Sin clave existe un modo copiar y pegar |

Tus claves se guardan **solo en tu computador** y nunca salen de él, salvo hacia Jira, Xray o la IA que elijas.

## Qué hace

- **Genera casos desde la HU**: eliges cuántos, cuántos casos borde y si son pruebas **manuales** o **automatizadas**.
- **Gherkin opcional** con palabras clave siempre en inglés (Scenario, Given, When, Then, And).
- **Consultas SOQL** de apoyo para Salesforce (solo SELECT).
- **Resumen del Test Set**: objetivo, alcance, fuera de alcance, supuestos y cobertura.
- **Publica en Xray** con validación caso a caso y tu confirmación: crea los Tests y, si quieres, el Test Set,
  Test Plan y Test Execution desde cero, o usa unos que ya existan.
- **Campos de Jira** en los issues nuevos: persona asignada, componentes, sprint activo y ambiente.
- **Asociar en lote**: trae los tests publicados y los asocia a un Set, Plan o Execution existente.

<p align="center"><img src="docs/app_generar.png" alt="Generar casos" width="85%"></p>
<p align="center"><img src="docs/app_publicar.png" alt="Publicar en Xray" width="85%"></p>

## Licencia

QAmino se distribuye bajo **[PolyForm Strict 1.0.0](LICENSE)**.

- ✓ Gratis para **uso no comercial**: uso personal, estudio, equipos de QA en su trabajo diario sin fines de
  venta, instituciones educativas, ONG y organismos públicos.
- ✗ No se permite modificarla, crear versiones derivadas, venderla ni redistribuirla.
- Para compartirla, comparte el enlace a este repositorio.

¿Encontraste un problema o tienes una idea? Abre un **[issue](https://github.com/barbaratap11/qamino.app/issues)**.
