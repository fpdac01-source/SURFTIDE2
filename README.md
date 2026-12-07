# SwellPro · Aplicación Móvil de Surf, Mareas y Previsión Marina (PWA)

Aplicación web progresiva (PWA) instalable directamente en **iOS (Safari)** y **Android (Chrome/Edge)** sin necesidad de pasar por App Store o Google Play.

## Características Principales
1. **Posicionamiento GPS Automático + Geocodificación Costera**: Detecta tu ubicación exacta al abrir la app y obtiene el nombre de tu costa/localidad, además de incluir un selector rápido con spots de España y del circuito mundial.
2. **Telemetría de Oleaje en Tiempo Real**: Altura significativa, rango de series, periodo pico, energía en kJ, brújula direccional animada, separación entre **Swell primario** y **Mar de viento**, e índice de calidad de surf (1 a 5 estrellas).
3. **Curva Mareal Astronómica & Coeficientes**: Gráfica SVG interactiva con marcador de hora actual, próximas pleamares/bajamares, tendencia (subiendo/bajando), coeficiente mareal y fase lunar.
4. **Viento y Meteorología Marina**: Detección automática de viento *Offshore / Cross-shore / Onshore*, rachas, temperatura del aire, temperatura superficial del mar, recomendación automática de grosor de neopreno, índice UV, presión atmosférica y horas de amanecer/ocaso.
5. **Previsión Detallada a 7 Días**: Desglose cada 3 horas e historial de mareas de varios días.
6. **Instalable en Móvil y Soporte Offline**: Incluye `manifest.json` y `sw.js` (Service Worker) con caché local.

## Cómo ejecutarla e instalarla en tu móvil
1. Descomprime este archivo `.zip`.
2. Sube la carpeta a cualquier hosting gratuito HTTPS (como **Netlify Drop**, **Vercel**, **GitHub Pages** o **Cloudflare Pages**) o ejecútala en local con un servidor estático (`npx serve .` o `python -m http.server 8080`).
3. Abre la URL en el navegador de tu teléfono:
   - **iPhone (Safari):** Pulsa *Compartir* → *Añadir a pantalla de inicio*.
   - **Android (Chrome):** Pulsa el botón *Instalar* dentro de la propia app o en el menú `⋮` → *Instalar aplicación*.
