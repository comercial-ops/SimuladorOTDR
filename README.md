[README.md](https://github.com/user-attachments/files/31395220/README.md)
# SimuladorOTDR
Simulador de OTDR online para educacion
# Simuladores de Fibra Óptica y OTDR

Herramientas educativas interactivas para formación de técnicos de fibra óptica: reflectometría (OTDR), interfaces de equipos reales y física de la fibra.

**🔗 Ver en vivo:** `https://TU-USUARIO.github.io/TU-REPO/` *(actualiza este link una vez publicado con GitHub Pages — ver instrucciones abajo)*

## Contenido

| Simulador | Descripción |
|---|---|
| [`simuladores/otdr-multimarca.html`](simuladores/otdr-multimarca.html) | GUI funcional de 3 marcas de OTDR (EXFO MAX-730B, VIAVI SmartOTDR, Grandway FHO5000) con 6 escenarios de enlace (P2P corto y largo alcance, FTTH, GPON con splitters), editor de eventos en vivo (conector, empalme, macrocurvatura, splitter) y física de reflectometría real (retrodispersión Rayleigh, reflexión de Fresnel, zona muerta, piso de ruido). |
| [`simuladores/fisica-fibra-optica.html`](simuladores/fisica-fibra-optica.html) | Qué ocurre dentro de la fibra al inyectar potencia: reflexión de Fresnel en el conector frontal, zona muerta, retrodispersión de Rayleigh, empalme de fusión y macrocurvatura — con animación del pulso y fórmulas físicas en pantalla. |

Ambos son archivos HTML autocontenidos (sin dependencias externas ni backend): se abren directamente en cualquier navegador.

## Cómo usarlos

- **Localmente:** descarga el `.html` que quieras y ábrelo con doble clic en tu navegador.
- **En línea:** una vez publicado con GitHub Pages (ver abajo), solo comparte el link.

## Publicar con GitHub Pages

1. Sube este repositorio a GitHub (ver sección siguiente si aún no lo has hecho).
2. En el repo: **Settings → Pages**.
3. En "Build and deployment" → **Source: Deploy from a branch**.
4. **Branch: `main`**, carpeta **`/ (root)`** → **Save**.
5. Espera 1–2 minutos; GitHub te dará el link `https://TU-USUARIO.github.io/TU-REPO/`.

## Subir estos archivos a tu repositorio existente

Desde la carpeta donde tengas clonado tu repositorio:

```bash
# copia estos archivos dentro de tu repo local, luego:
git add .
git commit -m "Agregar simuladores de OTDR y física de fibra óptica"
git push origin main
```

Si prefieres partir de cero clonando primero:

```bash
git clone https://github.com/TU-USUARIO/TU-REPO.git
cd TU-REPO
# copia index.html y la carpeta simuladores/ aquí dentro
git add .
git commit -m "Agregar simuladores de OTDR y física de fibra óptica"
git push origin main
```

## Alcance y limitaciones

Estos simuladores son herramientas **educativas** para practicar la lectura de trazas OTDR y entender los fenómenos físicos involucrados. Los valores de pérdida, reflectancia y fórmulas de macrocurvatura usan modelos simplificados con fines didácticos (documentado dentro de cada simulador con botones "Ver fórmulas"); no sustituyen mediciones reales ni el software oficial de los fabricantes.

Este proyecto **no está afiliado, patrocinado ni respaldado** por EXFO Inc., VIAVI Solutions ni Shanghai Grandway Telecom Tech Co. Los nombres de marca y modelo se usan únicamente con fines educativos y de referencia (nominative fair use), replicando el aspecto general de sus interfaces de usuario para fines de entrenamiento.

## Referencias técnicas (documentación oficial de los fabricantes)

Este repositorio **no incluye** los manuales de los fabricantes ni material bibliográfico con derechos de autor — solo enlaces a las fuentes oficiales para quien quiera profundizar:

- **EXFO MAX-700 / MAX-730B series** — Guías de usuario oficiales: [documents.exfo.com](https://documents.exfo.com/Products/UserGuides/User_Guide_OTDR_English_(1068770).pdf) · [exfo.com/en/resources/technical-documentation](https://www.exfo.com/en/resources/technical-documentation/)
- **VIAVI SmartOTDR** — Documentación oficial: [viavisolutions.com/en-us/literature](https://www.viavisolutions.com/en-us/literature/smartotdr-testing-solution-brochures-en.pdf) · [viavisolutions.com/support](https://www.viavisolutions.com/en/services-and-support/support/technical-assistance)
- **Grandway FHO5000 (Trimerx)** — Sitio y manuales oficiales: [grandwaytelecom.com/products/instrument/otdr](https://www.grandwaytelecom.com/products/instrument/otdr/1111.html) · [Manual oficial (PDF)](https://www.grandwaytelecom.com/Public/Uploads/uploadfile/files/20201030/FHO5000.pdf)
- **Splitters PON — pérdidas típicas de inserción:** norma **Telcordia GR-1209-CORE**
- **Teoría de reflectometría:** cualquier texto introductorio de "Optical Time Domain Reflectometry" o "Fiber Optic Communications" cubre retrodispersión de Rayleigh, reflexión de Fresnel y zona muerta.

## Licencia

El código de este repositorio se publica bajo licencia MIT (ver [`LICENSE`](LICENSE)). No aplica a nombres de marca, logotipos ni material de terceros mencionado arriba.
