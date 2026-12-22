# Petit Soleil

Mundo abierto en una ciudad costera: dos personajes entre los que puedes cambiar
en cualquier momento, coches, tuning, un perro, un teléfono con trabajos y
mensajes, policía con estrellas de búsqueda y un ciclo completo de día y noche
de 48 minutos.

Hecho por [SoyHckrcitoo](https://youtube.com/@soyhckrcitoo).

**Web:** https://soyhckrcitoo.github.io/Petit-Solei/
**Discord:** https://discord.gg/N5BPNCdPkS

## Estado de la descarga

Este repositorio guarda de momento el lanzador (`PetitSoleil.exe`), el manual
(`README.txt`) y los manifiestos de la build de Windows. **Todavía no contiene
el juego completo**: faltan `PetitSoleil/Binaries/`, `PetitSoleil/Content/Paks/`
y la carpeta `Engine/` de la build empaquetada, así que el `.exe` solo no puede
arrancar el juego.

La build completa se publicará como ZIP en
[Releases](https://github.com/SoyHckrcitoo/Petit-Solei/releases), no como
archivos sueltos en el repositorio. En cuanto esté subida, el botón de descarga
de la web apuntará directamente a ella.

## Requisitos

- Windows 10/11 de 64 bits
- Tarjeta gráfica con DirectX 12
- Mando compatible (opcional)

## Controles

### A pie

| Tecla | Acción |
| --- | --- |
| W A S D | Moverse |
| Ratón | Mirar |
| Shift izquierdo | Correr |
| Espacio | Saltar |
| Botón derecho | Apuntar (el francotirador usa la mira) |
| Botón izquierdo | Disparar / golpear / lanzar la granada |
| R | Recargar |
| Tab (mantener) | Rueda de armas |
| 1–9 / rueda | Cambiar de arma |
| Alt izquierdo (mantener) | Rueda de personajes |
| E | Entrar en el coche más cercano |
| G | Llamar al perro / que se quede |
| Flecha arriba | Teléfono: mensajes, cámara, trabajos, dinero, tiempo |

### En coche

| Tecla | Acción |
| --- | --- |
| W / S | Acelerar / frenar y marcha atrás |
| A / D | Girar |
| Espacio | Freno de mano |
| Botón izquierdo | Disparar desde la ventanilla |
| E | Salir (casi parado) |

Entra en el taller de tuning del mapa (icono de llave inglesa) y para en la
plataforma para comprar pintura, ruedas, neón y más.

### Menús y mando

- `Esc` o `M`: pausa en el mapa. `P`: pausa en la página del juego.
- En el mapa: clic para marcar destino, `X` lo borra, `C` centra en ti.
- `F7`: día, noche y amanecer por turnos.
- Mando: sticks para moverse y mirar, LT apuntar, RT disparar, X recargar,
  LB rueda de armas, View rueda de personajes, Y entrar/salir del coche,
  RB disparar desde el coche, cruceta arriba teléfono, Menu pausa.

## Optimización

En [`optimization/`](optimization/) hay una auditoría de la build actual,
presets gráficos listos para copiar (Rendimiento / Equilibrado / Calidad) y la
lista de cambios a aplicar en el proyecto de Unreal antes de empaquetar la
siguiente build.

Los ajustes del juego se guardan en `AppData\Local\PetitSoleil`; borra esa
carpeta para volver a los valores de fábrica.
