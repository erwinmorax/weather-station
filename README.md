# Weather Station

Weather Station es una **PWA** dedicada a la recolección de datos de un sensor **DHT22** este mismo enviando información mediante conexión Wifi siendo que una backend realizado en **Express** recolecte los datos enviados. La PWA cuenta con envio de datos en tiempo real, registro de logs, acceso de usuarios para administrar información, metricas del sistema, gestíon de usuarios, gráficas de comportamiento de los datos.

## Tecnologías

El proyecto para la recepción de datos enviados desde el dispositovo **ESP32** y el sensor **DHT22** se realizo los siguientes lenguajes y frameworks, para realizar el desarrollo de manera rapida y eficiente.

| Tecnología | Versión |
| --- | --- |
| `Node.js` | `20.20.2` |
| `Next.js` | `16.4.3` |
| `C/C++` | `20.19.3` |


### Estructura del Proyecto
```
├── backend
│   ├── src
│   │   ├── config
│   │   ├── controller
│   │   ├── dto
│   │   │   ├── auth
│   │   │   ├── log
│   │   │   └── telemetry
│   │   ├── middleware
│   │   ├── models
│   │   ├── routes
│   │   ├── service
│   │   ├── utils
│   │   └── app.js
│   ├── test
│   ├── .prettierignore
│   ├── .prettierrc
│   ├── README.md
│   ├── eslint.config.mjs
│   ├── index.js
│   ├── package.json
│   ├── pnpm-lock.yaml
│   └── pnpm-workspace.yaml
├── frontend
│   ├── app
│   ├── public
│   ├── .gitignore
│   ├── AGENTS.md
│   ├── README.md
│   ├── eslint.config.mjs
│   ├── next-env.d.ts
│   ├── next.config.ts
│   ├── package.json
│   ├── pnpm-lock.yaml
│   ├── pnpm-workspace.yaml
│   └── tsconfig.json
├── .gitignore
└── README.md
```