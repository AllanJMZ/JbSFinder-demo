# JbSFinder — Demo Interactiva de Portafolio

![Node.js](https://img.shields.io/badge/Node.js-24+-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-node%3Asqlite-003B57?logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/Automation-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Telegram](https://img.shields.io/badge/Alerts-Telegram%20Bot%20API-26A5E4?logo=telegram&logoColor=white)

> **Demo en vivo (GitHub Pages):** **[https://allanjmz.github.io/JbSFinder-demo/](https://allanjmz.github.io/JbSFinder-demo/)**
>
> *Este repositorio contiene únicamente la demo pública estática con datos de muestra. El motor completo de producción (conectores IMAP/APIs, SQLite y bot de Telegram) corre de forma privada 24/7 en GitHub Actions.*

---

## Qué puedes probar en la demo

- **Buscador instantáneo** por puesto, empresa, tecnología o zona (p. ej. `Playwright`, `Appium`, `Benito Juárez`, `Remoto`).
- **Filtros combinables** por portal (`OCCMundial`, `Indeed`, `LinkedIn`, `Computrabajo`, `Adzuna`, `Google Jobs`), zona/modalidad y palabra clave.
- **Destacado de beneficios (`★ Solo con SGMM`)**: prioriza vacantes que mencionan Seguro de Gastos Médicos Mayores sin descartar las demás.
- **Seguimiento personal en `localStorage`**: marca vacantes como **Guardadas (`♥`)**, **Postuladas (`✓`)** u **Ocultas (`×`)** y alterna entre pestañas.
- **Exportación directa a CSV (`↓ CSV`)** con codificación UTF-8 BOM lista para Excel usando únicamente los resultados filtrados.

---

## Arquitectura del sistema completo (JbSFinder)

```mermaid
flowchart LR
  subgraph Fuentes["Fuentes de Ingesta (Híbridas)"]
    IMAP["Gmail IMAP\n(OCC, Indeed, LinkedIn, Computrabajo)"]
    ADZ["Adzuna MX API\n(Oficial)"]
    SERP["SerpApi Google Jobs\n(Oficial)"]
    LOCAL["Bandeja Local\n(.eml / .html)"]
  end

  subgraph Core["Procesamiento y Filtrado"]
    PARSE["Parsers HTML / EML\n(JSON-LD, __NEXT_DATA__, DOM)"]
    MATCH["Motor de Keywords\n(Acentos, límites de palabra,\nzonas y destacado SGMM)"]
  end

  subgraph Storage["Persistencia (SQLite)"]
    DB[("data/jobs.db\nDeduplicación por fingerprint\n+ historial y cooldowns")]
  end

  subgraph Salidas["Salidas y Notificaciones"]
    TG["Telegram Bot API\n(Solo vacantes nuevas)"]
    DASH["Tablero HTML Minimalista\n(Filtros en vivo + localStorage)"]
    EXP["Exportación CSV / JSON\n(UTF-8 BOM para Excel)"]
  end

  IMAP --> PARSE
  LOCAL --> PARSE
  PARSE --> MATCH
  ADZ --> MATCH
  SERP --> MATCH
  MATCH --> DB
  DB --> TG
  DB --> DASH
  DB --> EXP
```

---

## Decisiones de ingeniería destacadas

- **Ingesta híbrida resiliente:** combina alertas oficiales por correo (IMAP) y APIs oficiales (Adzuna MX y SerpApi Google Jobs) evitando scraping frágil frente a bloqueos anti-bot.
- **Optimización IMAP 5×:** migración de descargas secuenciales (`fetchOne`) a descarga en lote con streaming (`client.fetch`), reduciendo el tiempo de lectura de ~236 vacantes de **39.2 s a 8.0 s**.
- **Deduplicación determinista:** `fingerprint` basado en ID nativo del portal o hash SHA-256 de URL canónica limpia (sin parámetros `utm_*`/`gclid`) para garantizar cero alertas duplicadas en Telegram.
- **Ejecución Serverless 24/7 con control de cuotas:** automatizado cada hora en GitHub Actions persistiendo `data/jobs.db` con `actions/cache` y respetando intervalos mínimos por API.
- **Calidad validada:** 16 pruebas unitarias y de integración con `node:test` cubriendo parsers, motor de palabras clave, deduplicación SQLite, exportadores y pipeline de notificaciones.
