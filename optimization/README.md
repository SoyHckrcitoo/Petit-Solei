# Optimización de Petit Soleil

## Auditoría de la build actual (manifiestos del repositorio)

Lo que hay en GitHub no es el juego: es el lanzador de 236 KB, el manual y tres
manifiestos. Esos manifiestos describen la build empaquetada de Unreal que
falta, y dan una foto clara de dónde está el peso:

- **19.673 archivos** en el pak (manifiesto UFS): 12.852 `.uasset` y
  4.775 `.ubulk` (datos de mallas y texturas en streaming).
- **City Sample domina**: unos 6.311 archivos de `CitySampleBuildings`, 935 de
  `CitySampleVehicles` y 2.468 de `Characters`. El contenido propio
  (`Content/PetitSoleil`) son 5.866 archivos.
- **337 archivos de MetaHumans** y 527 de audio: personajes y sonido son el
  siguiente bloque tras la ciudad.
- Quedan restos que no deberían ir en una build de jugador: archivos de
  depuración (`.pdb` en el manifiesto Debug), 37 archivos de plugins de
  editor, contenido VR y vídeos de ejemplo de plugins (`Content/Movies`).
- Los manifiestos no traen tamaños, así que no se puede saber el peso en GB
  sin la build completa. Cualquier cifra de FPS o de tamaño antes de tenerla
  sería inventada.

Conclusión: el juego se puede aligerar mucho sin tocar la ciudad que se ve,
recortando lo que el jugador nunca carga y bajando el coste de lo que sí.

## Ya hecho en este repositorio

- **Presets gráficos** en [`presets/`](presets/): Rendimiento (720p),
  Equilibrado (1080p con resolución dinámica) y Calidad (1080p nativo).
  Se copian como `GameUserSettings.ini` en
  `%LOCALAPPDATA%\PetitSoleil\Saved\Config\Windows\`.
- **`.gitignore`** para que la build empaquetada, los `.pak` y los `.pdb` no
  vuelvan a subir como archivos sueltos: la descarga va en Releases.

## A aplicar en el proyecto de Unreal antes de empaquetar

En orden de impacto esperado:

1. **Empaquetado**: configuración Shipping, IoStore activado y compresión
   Oodle en los paks. Sin archivos de depuración (`Include Debug Files` fuera)
   y sin el `.pdb`.
2. **Plugins**: desactivar los que el juego no usa (VR, Interchange, NNE,
   Online si no hay multijugador, ejemplos de Movies). Cada plugin activo mete
   contenido y binarios en la build.
3. **City Sample**: es la base de la ciudad y lo más pesado. Revisar qué
   edificios y vehículos aparecen de verdad en el mapa y excluir el resto del
   cocinado (`Directories to never cook` / reglas de empaquetado), en vez de
   cocinar la muestra entera.
4. **World Partition + HLOD**: la ciudad debe cargar por celdas alrededor del
   jugador, con HLOD para lo lejano. Es el cambio que más se nota en tirones
   al conducir rápido.
5. **Nanite y texturas**: Nanite en edificios y vehículos (con fallback para
   gráficas sin soporte), tamaño máximo de textura revisado en lo que nunca se
   ve de cerca, y pool de streaming acorde a la VRAM objetivo.
6. **Lumen y sombras**: Lumen por software en el preset bajo, distancia de
   sombras virtuales recortada en Rendimiento/Equilibrado. La iluminación es
   el coste fijo más alto de una ciudad así.
7. **Multitudes y tráfico**: densidad de peatones y coches por preset, con
   distancia de aparición y de simulación separadas; lo que no se ve no se
   simula (tick e IA dormidos lejos del jugador).
8. **MetaHumans**: nivel de detalle forzado según distancia y, si un personaje
   solo se ve de lejos, versión simplificada. Son caros de pelo y piel.
9. **Shaders**: precaché de PSO activada para que la primera vez que se ve
   cada material no dé un tirón.
10. **Medir antes y después**: misma ruta de prueba (playa → centro en coche,
    de día y de noche) con `stat fps`, `stat unit` y captura de
    Unreal Insights. Sin esa comparación no se da por bueno ningún cambio.

## Cómo publicar la build optimizada

1. Empaquetar Shipping para Win64 con lo de arriba.
2. Comprimir la carpeta de la build en un ZIP (`PetitSoleil-Win64.zip`).
3. Subirlo como asset de una **Release** de este repositorio (el límite por
   archivo es 2 GB; si pesa más, partir en volúmenes o usar otro alojamiento
   y enlazarlo).
4. Actualizar el botón de descarga de la web (`docs/index.html`) a esa
   Release y anotar en las notas el peso y los cambios de rendimiento.
