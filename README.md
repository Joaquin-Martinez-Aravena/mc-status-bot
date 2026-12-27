# mc-status-bot

Bot de Discord que muestra el estado y los jugadores de un servidor de Minecraft, y avisa en un canal cuando se
enciende o se apaga. Está hecho en Node.js con [discord.js](https://discord.js.org) y consulta al servidor
directamente, sin pasar por una API de terceros.

Lo hice para un servidor alojado en [Aternos](https://aternos.org), que se apaga solo cuando no hay nadie jugando.

## Qué hace

- **`/estado`:** responde si el servidor está encendido, cuántos jugadores hay, quiénes son (si el servidor entrega
  la lista), el mensaje de bienvenida (MOTD) y el ícono.
- **Presencia:** el bot muestra `🟢 3/20 jugadores` u `🔴 Offline` en su propio estado de Discord.
- **Avisos:** escribe en un canal solo cuando el estado cambia, para no llenarlo de mensajes.

## Cómo funciona

El bot abre una conexión TCP y usa el *Server List Ping*, el mismo protocolo con que el juego muestra la lista de
servidores. El protocolo está implementado en `src/mcStatus.js` solo con el módulo `net` de Node.

La primera versión usaba una API pública, pero servicios como mcsrvstat.us mostraban como apagados servidores de
Aternos que tenían gente jugando. Consultar directo dejó dos casos por resolver:

- **Conexiones cortadas:** Aternos a veces cierra la conexión sin responder. El bot hace hasta 4 intentos, de máximo
  5 segundos cada uno, antes de darlo por apagado.
- **Servidores apagados que responden:** Aternos puede contestar por un servidor suspendido con el texto «This server
  is offline». El bot lo reconoce y lo muestra como apagado.

| Archivo | Qué contiene |
|---|---|
| `index.js` | Conexión con Discord, comando `/estado`, consulta periódica y avisos |
| `config.js` | Lectura y validación de las variables de entorno |
| `src/mcStatus.js` | Consulta al servidor de Minecraft |
| `src/statusEmbed.js` | Textos y tarjeta que se muestran en Discord |
| `test/` | Tests con el ejecutor que trae Node |

## Instalación

Necesitas Node.js 18.17 o superior y una aplicación con bot en el
[Developer Portal de Discord](https://discord.com/developers/applications).

1. Invita el bot a tu servidor de Discord con los scopes `bot` y `applications.commands`. En el canal de avisos
   necesita permiso para ver el canal y enviar mensajes.
2. Clona el repositorio e instala las dependencias:

   ```bash
   git clone https://github.com/Joaquin-Martinez-Aravena/mc-status-bot.git
   cd mc-status-bot
   npm install
   cp .env.example .env
   ```

3. Completa `.env` con tus valores:

   | Variable | Qué es |
   |---|---|
   | `DISCORD_TOKEN` | Token del bot. Es secreto: `.env` está en `.gitignore` y no se sube |
   | `CLIENT_ID` | Application ID, en el Developer Portal |
   | `GUILD_ID` | ID de tu servidor de Discord |
   | `SERVER_IP` | Dirección del servidor de Minecraft, por ejemplo `example.aternos.me:12345`. Sin puerto usa 25565 |
   | `STATUS_CHANNEL_ID` | ID del canal donde se envían los avisos |
   | `POLL_INTERVAL_MINUTES` | Minutos entre consultas. Opcional, 120 por defecto |

4. Inicia el bot:

   ```bash
   npm start
   ```

## Tests

```bash
npm test
```

## Despliegue

El bot tiene que estar siempre corriendo para actualizar su presencia y enviar avisos. En un hosting de bots como
bot-hosting.net, conecta el repositorio, define las variables de entorno en el panel y usa `index.js` como archivo de
inicio. El repositorio también incluye `discloud.config` para Discloud.

## Limitaciones

- Un cambio de estado se nota en la siguiente consulta, no al instante. Con el valor por defecto puede tardar hasta
  2 horas; baja `POLL_INTERVAL_MINUTES` si necesitas avisos más rápidos.
- El estado anterior se guarda en memoria: si el servidor cambia mientras el bot está detenido, no hay aviso.
- Si el servidor no responde a ningún intento, se muestra como apagado aunque la falla sea de la red.
- Solo lee el estado. No puede encender el servidor.

## Licencia

[MIT](LICENSE)
