# Delga Panel

Panel de creador para los canales **Delgatronics** y **Delgafutbol** (YouTube y TikTok). Se instala en el celular como app (PWA) y se actualiza solo cada hora con GitHub Actions.

**App:** https://wuilkindelgado-cell.github.io/delga-panel/ (pide la clave del panel; sin ella los datos no se pueden leer).

## Qué hace

- Muestra suscriptores, vistas, likes e interacción de los 4 canales y de cada video.
- Recomienda qué publicar y a qué hora, según lo que mejor ha rendido cada día de la semana.
- Pestaña **Plan**: calendario de producción semanal (también como `.ics` para el calendario del iPhone).
- Pestaña **Grabar**: guion pendiente → teleprompter → grabar audio → se envía a un repo privado (buzón) para que la PC lo procese.
- Funciona sin conexión (service worker) y puede enviar avisos push.

## Cómo funciona

```
PC (motor/delga.py) ──► repo + estado cifrado ──► GitHub Actions (cada hora)
                                                    │  descifra tokens, pide métricas a YouTube y TikTok
                                                    ▼
                                    datos.enc.json (AES-256-GCM) ──► app web (descifra con WebCrypto)
```

- Los datos se publican **cifrados** (AES-256-GCM, clave derivada con PBKDF2). El repo es público, pero sin la clave los archivos `.enc.json` son ilegibles.
- Los tokens de las cuentas viven fuera del repo (en la PC) o cifrados con un secreto de GitHub (`DELGA_ESTADO_CLAVE`).

## Estructura

| Ruta | Qué es |
|---|---|
| `index.html`, `app.js`, `plan.js`, `grabar.js`, `sw.js` | App web (PWA) |
| `grabar/` | Acceso directo a la pestaña de grabación |
| `motor/delga.py` | CLI en Python: conectar cuentas, métricas, análisis, editar y subir videos |
| `motor/lib/` | YouTube Data/Analytics API, TikTok API v2, cifrado, calendario, buzón, push |
| `.github/workflows/actualizar.yml` | Actualización automática cada hora |
| `datos.enc.json`, `estado.enc.json`, `recordatorios.ics` | Datos generados por el bot (no editar a mano) |
| `privacidad.html`, `condiciones.html` | Páginas que exige la app de TikTok |

## Usar el motor en la PC

```bash
cd motor
pip install -r requirements.txt
python delga.py estado            # qué cuentas están conectadas
python delga.py auth todos        # conectar YouTube y TikTok (abre el navegador)
python delga.py metricas --publicar
python delga.py analizar          # recomendaciones
```

Canales: `yt-delgatronics`, `yt-delgafutbol`, `tt-delgatronics`, `tt-delgafutbol`.

**Tecnologías:** JavaScript (PWA, WebCrypto), Python, YouTube Data API v3, TikTok API v2, GitHub Actions, GitHub Pages.
