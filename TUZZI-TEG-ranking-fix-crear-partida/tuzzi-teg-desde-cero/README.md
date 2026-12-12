# TUZZI TEG — proyecto nuevo desde cero

Juego de estrategia y conocimiento futbolero para dos jugadores. Implementación independiente con Node.js, Express y Socket.IO. No utiliza Claude, Cloud Game ni Firebase.

## Ejecutar localmente

```bash
npm install
npm start
```

Abrir `http://localhost:3000`.

## Publicar en Render

1. Subir el contenido de esta carpeta a la raíz de un repositorio GitHub.
2. En Render, elegir **New → Blueprint** y conectar ese repositorio.
3. Render detecta `render.yaml`, instala dependencias y ejecuta `npm start`.

Health check: `/health`.

## Reglas incluidas en el motor

- Dos jugadores, sala privada por código/enlace y lobby.
- Preparación con cuenta regresiva de 15 segundos.
- Partida de 20 minutos.
- 24 clubes repartidos entre Argentina, España, Italia, Inglaterra, Alemania y Francia.
- Turnos alternados, ataques, preguntas con 60 segundos y conquista de territorios.
- Pregunta escrita (4 puntos) u opciones (2 puntos).
- Territorios especiales aleatorios: tres por jugador; recompensa especial de 8 puntos escrita o 4 por opciones; bonificación de 2 puntos por cada territorio especial propio cada dos turnos.
- Disputa de territorio ocupado con respuestas privadas de proximidad; empate conserva el territorio el defensor.
- Escudos consultados desde Wikipedia cuando están disponibles, banderas por país y leyendas históricas identificadas en el tablero.

## Banco de preguntas: pendiente de carga verificada

El motor admite bancos externos. Para cargarlos:
- Copiar `data/questions.example.json` como `data/questions.json`.
- Copiar `data/proximity.example.json` como `data/proximity.json`.
- Agregar preguntas con respuestas comprobadas. El objetivo acordado es un mínimo de 100 preguntas por club y 100 preguntas de proximidad por territorio. El proyecto nuevo todavía no incluye ese volumen de preguntas verificadas; no se rellenaron con datos inventados.

Formato de pregunta:

```json
{
  "text": "¿En qué año ...?",
  "answer": "1901",
  "options": ["1898", "1901", "1905", "1910"]
}
```

Para preguntas de proximidad, el campo `answer` debe ser numérico.

## Nota de despliegue

Las salas viven en memoria del proceso. En un plan gratuito, un reinicio o suspensión del servicio puede terminar las partidas activas. Para una versión con persistencia de salas se deberá incorporar almacenamiento compartido.

## Ranking de victorias
El ranking histórico registra partidas jugadas, puntos acumulados y victorias por perfil de navegador (ID local guardado junto al nombre). Se ordena por victorias y luego por puntos. El servidor guarda los datos en `data/ranking.json`; se puede indicar otra ubicación con `RANKING_FILE`. En Render, el sistema de archivos del servicio puede reiniciarse al redeployar o reiniciar. Para conservar el ranking de forma permanente en Render, configurá un disco persistente y apuntá `RANKING_FILE` a su ruta montada.
