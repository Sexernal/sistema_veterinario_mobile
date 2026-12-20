# Veterinary app for pet owners

[Leer en español](README.es.md)

**React Native · Expo · TypeScript** — Pet owners can choose a pet, check appointment times and consult medical and vaccination records. The app shares its [Express API](https://github.com/Sexernal/api_express_mysql_produccion) with the [staff portal](https://github.com/Sexernal/sistema_veterinario/tree/update-2026-02-07-ultima-subida).

![Booking flow · GET /citas/slots → slotSelected → POST /citas](docs/flow.svg)

## Follow a booking

1. The [booking screen](app/agendar-cita.tsx#L176) requests available slots for the chosen date and visit type.
2. Changing the date clears the previous selection. The owner chooses a time from the new list.
3. The screen [submits the appointment](app/agendar-cita.tsx#L247) to the API. The request includes the selected start time.

The [vaccination book](app/libro-vacunas.tsx) groups doses into series for each pet. The [medical history screen](app/historial-medico.tsx) loads the records for the selected pet.

## Run locally

Use Node.js, npm and an Expo environment compatible with the versions in [package.json](package.json). Connected screens need a test owner, a pet and a compatible [backend and schema](https://github.com/Sexernal/api_express_mysql_produccion/blob/main/INSTALL.md).

```sh
git clone https://github.com/Sexernal/sistema_veterinario_mobile.git
cd sistema_veterinario_mobile
npm install
```

Before signing in, point `API_URL` in [services/api.ts](services/api.ts) to your own test API. The base URL includes `/api/v1` and must be reachable from the device. A physical phone's `localhost` refers to the phone.

Run `npm start` to launch Expo. The repository also defines `npm run android`, `npm run ios` and `npm run lint`.

**Manual check.** Select a time, change the day and confirm that booking requires a new time. Use a test system for any submission.
