# GAMVORAQ | Tu universo gamer

Proyecto académico y de portafolio: aplicación web progresiva (PWA) orientada a la comunidad gamer, la convivencia y la organización de partidas.

![GAMVORAQ en modo demostración](public/screenshots/home-wide.png)

## Funcionalidades del proyecto

- Perfiles, biblioteca de juegos, comunidades y squads.
- Mensajería, traducción, agenda y búsqueda de compañeros.
- VORA: asistente de bienestar, herramientas y minijuegos.
- Interfaz adaptable, instalación PWA, internacionalización y soporte offline parcial.
- Integración de arquitectura con Supabase: Auth, PostgreSQL, Storage, Realtime y Edge Functions.

## Tecnologías

JavaScript modular (ES Modules), HTML, CSS, Vite, Lucide, Supabase JS, Service Worker, Web App Manifest y pruebas con Node.js.

## Ejecutar localmente

Requisitos: Git y Node.js 22 (22.12 o superior).

```bash
npm ci
npm run dev
```

Abre la dirección local que muestre Vite (habitualmente http://localhost:5173). Selecciona **Explorar la demostración**. No se necesitan credenciales ni conexión a una base de datos propia.

```bash
npm test
npm run check:pwa
npm run build
```

## Alcance de la edición pública

Esta edición contiene el frontend, los recursos, las interfaces de integración y una selección de pruebas de frontend. La demostración utiliza datos de ejemplo; no equivale a una instancia de producción. La autenticación real, sincronización entre usuarios, notificaciones remotas y servicios de backend requieren una infraestructura independiente configurada por el equipo. Las funciones de servidor, migraciones SQL, políticas de base de datos, pruebas que dependen del código privado, guías internas, credenciales y configuración vinculada a producción no se distribuyen. Algunas funciones externas de la demo pueden requerir internet.

El proyecto de producción no debe vincularse a este repositorio público. Las variables VITE_ se incluyen en el código del navegador al compilar; no almacenar secretos en ellas. Para integrar un backend de desarrollo, usar una instancia separada, políticas RLS y únicamente sus claves públicas en el cliente.

## Colaboración

Trabajar en ramas individuales y enviar pull requests hacia `main`. Consultar [COLABORACION.md](COLABORACION.md).

## Derechos

No se concede una licencia general de reutilización del código propio con esta edición. Se mantienen las licencias de terceros aplicables a las dependencias y recursos. Revisar los derechos de los recursos antes de redistribuirlos.
