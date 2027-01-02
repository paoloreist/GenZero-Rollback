# GenZero Rollback + Fightcade

Emulador para Windows de 64 bits con juego local, P2P, Radmin opcional, Kaillera y una copia independiente de Fightcade 2.

[Descargar el instalador sin ROM](https://github.com/paoloreist/GenZero-Rollback/releases/latest) · [Cambios de la versión](CAMBIOS.md)

## Primera partida

1. En la última publicación, descargá el archivo cuyo nombre termina en **Sin-ROM.exe**. El ZIP automático de GitHub contiene la documentación.
2. Instalá GenZero en una carpeta propia. Conservá tu instalación anterior hasta comprobar que la nueva funciona.
3. Abrí **GenZero Rollback**. Desde el selector de juego importá tu propia copia de **Ultimate Mortal Kombat 3 USA para Sega Genesis** en BIN o ZIP. El emulador comprueba el contenido y prepara el archivo que necesita Fightcade.
4. Configurá y probá los mandos. Entrá en **Jugar local** para comprobar que la ROM inicia.
5. Para jugar en línea, usen el mismo juego y la misma versión de GenZero en los dos equipos.

## Quién decide los ajustes de la 0.98

Usen la 0.98 en ambas PC. El anfitrión guarda sus preferencias antes de crear la partida. En Fightcade le corresponde a quien recibe P1, que puede ser distinto de quien mandó el desafío. El invitado toma el perfil para esa partida y conserva sus preferencias personales para la próxima.

- En **Red y video online** elegí motor, VSync y velocidad de CPU. Recomendamos empezar con Direct3D 11, VSync activado y CPU 2×. Si el motor falla en una PC, esa PC puede seguir con DirectDraw sin VSync. La velocidad de la partida se mantiene.
- En **Red y video online** también podés ajustar RunAhead. Para usar el mismo número en las dos máquinas, fijá 0, 1, 2 o 3 cuadros. Con 0 desactivás la anticipación visual. En Automático cada PC ajusta los cuadros según su carga.
- El anfitrión controla el delay y los mensajes por paquete en P2P, Radmin y Kaillera. En la conexión LAN casual de Fightcade se aplican las preferencias de P1 cuando el servicio deja libre el delay. En Fightcade por Internet y en ranked se conserva la configuración de red del servicio. En ranked, P1 puede elegir 1× o 2× antes de empezar la serie. Las partidas retomadas conservan la velocidad del guardado.

Al crear un perfil o restaurar los ajustes, el modo local y el online arrancan con Direct3D 11, VSync activado, CPU 2× y RunAhead automático. Podés guardar valores distintos para cada modo. En local, RunAhead funciona con UMK3 USA original.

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
