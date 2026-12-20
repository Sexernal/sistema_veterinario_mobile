# Aplicación veterinaria para propietarios

[Read in English](README.md)

**React Native · Expo · TypeScript** — Permite elegir una mascota, consultar horarios y revisar su historial médico y sus vacunas. Comparte la [API de Express](https://github.com/Sexernal/api_express_mysql_produccion) con el [portal del personal](https://github.com/Sexernal/sistema_veterinario/tree/update-2026-02-07-ultima-subida).

![Flujo de reserva de citas · GET /citas/slots → slotSelected → POST /citas](docs/flow.svg)

## Cómo se agenda una cita

1. La [pantalla de reserva](app/agendar-cita.tsx#L176) consulta los horarios disponibles para la fecha y el tipo de consulta.
2. Cuando cambia la fecha, la aplicación borra la selección anterior. El propietario elige un horario de la lista actualizada.
3. La pantalla [envía la cita](app/agendar-cita.tsx#L247) a la API con la hora de inicio elegida.

El [carné de vacunas](app/libro-vacunas.tsx) agrupa las dosis por serie para cada mascota. La [pantalla de historial](app/historial-medico.tsx) consulta las fichas de la mascota seleccionada.

## Ejecución local

Usá Node.js, npm y un entorno Expo compatible con las versiones de [package.json](package.json). Las pantallas conectadas requieren un propietario de prueba, una mascota y un [servidor con el esquema correspondiente](https://github.com/Sexernal/api_express_mysql_produccion/blob/main/INSTALL.es.md).

```sh
git clone https://github.com/Sexernal/sistema_veterinario_mobile.git
cd sistema_veterinario_mobile
npm install
```

Antes de iniciar sesión, ajustá la constante `API_URL` de [services/api.ts](services/api.ts) para que apunte a tu API de pruebas. La dirección debe incluir `/api/v1` y ser accesible desde el dispositivo. En un teléfono físico, `localhost` se refiere al propio teléfono.

Ejecutá `npm start` para iniciar Expo. El proyecto también define `npm run android`, `npm run ios` y `npm run lint`.

**Comprobación manual.** Elegí un horario, cambiá el día y comprobá que la aplicación solicite otra hora antes de reservar. Ejecutá los envíos en un entorno de prueba.
