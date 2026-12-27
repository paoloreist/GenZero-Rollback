# GenZero Rollback + Fightcade

Emulador para Windows de 64 bits con juego local, P2P, Radmin opcional, Kaillera y una copia independiente de Fightcade 2.

[Descargar el instalador sin ROM](https://github.com/paoloreist/GenZero-Rollback/releases/latest) · [Cambios de la versión](CAMBIOS.md)

## Primera partida

1. En la última publicación, descargá el archivo cuyo nombre termina en **Sin-ROM.exe**. El ZIP automático de GitHub contiene la documentación.
2. Instalá GenZero en una carpeta propia. Conservá tu instalación anterior hasta comprobar que la nueva funciona.
3. Abrí **GenZero Rollback**. Desde el selector de juego importá tu propia copia de **Ultimate Mortal Kombat 3 USA para Sega Genesis** en BIN o ZIP. El emulador comprueba el contenido y prepara el archivo que necesita Fightcade.
4. Configurá y probá los mandos. Entrá en **Jugar local** para comprobar que la ROM inicia.
5. Para jugar en línea, usen el mismo juego y la misma versión de GenZero en los dos equipos.

## Elegí cómo jugar

| Modo | Cómo empezar |
| --- | --- |
| P2P | Uno crea la partida y comparte la invitación en privado. El rival selecciona unirse y la pega. |
| Radmin | Abrí Redes Radmin. Creá o agregá una red compartida y conectate antes de iniciar P2P. Esta edición viene sin redes precargadas. |
| Kaillera | Entren al mismo servidor. Desafiá a tu rival y elegí la conexión. El rival recibe el desafío y lo acepta. |
| Fightcade 2 | Abrí el cliente incluido desde GenZero. Entren al canal MD_UMK3U y usen un desafío. Test Game solo comprueba el inicio local. |

Durante la partida, **T** abre el chat, **Enter** envía y **Esc** cancela. La grabación MP4 se inicia manualmente. Encontrás el historial, las repeticiones y los videos en Herramientas. Para retomar, elegí deliberadamente una pelea guardada con el mismo rival en un modo compatible. Las clasificatorias empiezan desde cero.

## Comprobar el archivo

Compará el resultado de Get-FileHash en PowerShell con el archivo SHA256SUMS.txt de la misma publicación.

Esta distribución independiente incluye instaladores y documentación. La disponibilidad de los servicios de terceros y la validación de los resultados dependen de sus operadores.
