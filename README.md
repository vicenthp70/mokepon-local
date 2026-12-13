# Mokepon — versión original local

Versión original de Mokepon, tal como corría en la PC local de Vicente, antes de publicarla en línea. Juego tipo Pokémon en HTML/CSS/JavaScript con canvas (elegir mascota, moverse en un mapa, colisionar con enemigos y combatir con ataques de fuego/agua/tierra), con backend en Node.js/Express que maneja jugadores, posiciones y ataques.

## Cómo correrla

```bash
npm install
node index.js
```

Luego abre http://localhost:8080 en el navegador.

Nota: el cliente (`public/js/mokepon.js`) apunta al servidor en la red local original, `192.168.100.10:8080`. Para jugar en otra red, cambia esa IP por la de la máquina donde corra el servidor, o por `localhost` si juegas en la misma computadora.

La versión multijugador en línea vive en [vicenthp70/mokepon](https://github.com/vicenthp70/mokepon).
