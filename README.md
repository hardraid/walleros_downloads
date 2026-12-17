# Walleros

![Walleros: FPS de arena procedural y destructible](assets/banner.jpg)

Shooter multijugador en ciudades generadas, con edificios que se rompen y se
derrumban, y bots para jugar sin conexión. Hasta 20 jugadores, entre Windows y
macOS.

**Última versión: v1.2.5** (Windows x64 · macOS Universal)

## Descargar v1.2.5

| Plataforma | Descarga | Tamaño |
|-----------|----------|--------|
| Windows x64 | [Walleros_v1.2.5_windows_x64.zip](v1.2.5/Walleros_v1.2.5_windows_x64.zip) | 50 MB |
| macOS Universal (Intel y Apple Silicon) | [Walleros_v1.2.5_macos_universal.zip](v1.2.5/Walleros_v1.2.5_macos_universal.zip) | 81 MB |

[SHA-256 de los ZIP](v1.2.5/SHA256SUMS)

Para jugar en línea, todos tienen que usar la misma versión.

### Windows

Extraé el ZIP completo en una carpeta y abrí `Walleros.exe`. Dejá los demás
archivos al lado del ejecutable. El juego no está firmado, así que Windows puede
mostrar un aviso la primera vez.

- Si se cierra al arrancar, ejecutá **Walleros-Compatibility.bat**. El registro
  queda en `%LOCALAPPDATA%\Walleros\Diagnostics\compatibility.log`.
- Si se congela o se cierra durante la partida, ejecutá
  **Walleros-Diagnostico.bat**. El registro queda en
  `%LOCALAPPDATA%\Walleros\Diagnostics\diagnostico.log`.

### macOS

Descomprimí, mové `Walleros.app` a Aplicaciones y abrila. La app no está
notarizada por Apple: si macOS la bloquea la primera vez, andá a **Ajustes del
Sistema → Privacidad y seguridad → Abrir igualmente**.

## Novedades de la v1.2.5

- **Derrumbes nuevos.** Los edificios crujen antes de caer, los pedazos grandes
  caen enteros y conservan su pintura, y lo que se queda sin apoyo ya no flota.
  El polvo nace donde golpea la masa y cada trozo suena según su peso.
- **Ruinas compartidas.** Los restos grandes sirven de cobertura y quedan en el
  mismo lugar para todos, también para quien entra tarde.
- **Mapas con más variedad.** Barrios con identidad propia, terreno con cantera
  o cauce seco, monumentos y fuentes que se rompen, y cobertura mejor repartida.
- **Cielo y vegetación.** Estrellas, luna y nubes nuevas; árboles con hojas
  recortadas, corteza por especie y hojas que vuelan con el viento.
- **Sonido.** Disparos, ecos, derrumbes y vidrios rehechos. La música cambia con
  el mapa y la intensidad.
- **Cuchillo.** Puñalada cargada, embestida, choque de hojas y ejecución por la
  espalda.
- **Interfaz.** HUD rediseñado, con tres tamaños para elegir.
- **Bots.** Coordinan mejor y aprenden de sus partidas.
- **Más fluido.** Menos caídas de cuadros después de explosiones y derrumbes.

Compilada desde el commit `33423e0` del repositorio del juego.

## Servidor dedicado

| Plataforma | Descarga | Tamaño |
|-----------|----------|--------|
| Windows x64 | [Walleros_v1.2.5_windows_x64_server.zip](v1.2.5/Walleros_v1.2.5_windows_x64_server.zip) | 47 MB |
| macOS Universal | [Walleros_v1.2.5_macos_universal_server.zip](v1.2.5/Walleros_v1.2.5_macos_universal_server.zip) | 81 MB |

El servidor se anuncia en la red local, así que el buscador del juego lo
encuentra sin escribir la IP.

## Unirse desde el navegador

El [directorio de servidores](https://walleros-server-directory.vercel.app/)
puede abrir una partida con el botón **Unirse en Walleros**. Antes hay que
registrar el enlace una sola vez:

- **Windows:** ejecutá `register_protocol_windows.bat`, que viene en el ZIP.
  Repetilo si movés el juego de carpeta.
- **macOS:** abrí Walleros una vez después de moverla a Aplicaciones.

Los enlaces nunca llevan contraseñas; el juego las pide adentro.

## Requisitos

- Windows 10/11 x64, o macOS 10.15 o posterior.
- Placa de video compatible con Vulkan (Windows) o Metal (macOS).

## Versiones anteriores

- [v1.2.3](v1.2.3)
- [v1.2.2](v1.2.2)
- [v1.2.1](v1.2.1)
- [v1.2.0](v1.2.0)
- [v1.1.1](v1.1.1)
- [v1.1.0](v1.1.0)
- [v1.0.0](v1.0.0)

