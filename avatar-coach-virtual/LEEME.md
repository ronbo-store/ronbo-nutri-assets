# Avatar del RONBO COACH VIRTUAL — set de arte

Este es el arte completo de la mascota del **RONBO COACH VIRTUAL**, el ayudante que
habla de la app RONBO FIT: una mascota 3D suave tipo peluche, de frente mirando a
la cámara, con rastas, perilla, cadena dorada, audífonos y la gorra con el logo
«RONBO FIT». Set creado y aprobado por Ronald el **2026-11-05** y organizado en
esta carpeta ese mismo día por su pedido («guárdalos todos bien organizado en
el repositorio»).

## Las 13 piezas

**Avatar principal**

- `avatar-principal.png` — El arte original aprobado: la mascota cómica (sonrisa
  enorme, ojos abiertos) con el logo de RONBO FIT en la gorra. De este archivo
  salió, reducido a WebP 512×512, el avatar que hoy se ve en la app.
- `avatar-principal-transparente.png` — **Recorte maestro con fondo
  transparente** del avatar principal (1600×1600 RGBA), producido por el
  paquete 764 (2026-12-16) separando el fondo turquesa horneado del original
  sin redibujar la mascota: es EL activo a reutilizar cuando Ronbo vaya sobre
  otro fondo. Su versión web (`web/ronbo-entrada.webp`, 760 px) es la que usa
  la pantalla de entrada de la app.

**Expresiones** (la misma mascota, para cuando el coach reaccione según el momento)

- `expresion-carcajada.png` — Carcajada: riendo con los ojos cerrados.
- `expresion-guino.png` — Guiño cómplice con el pulgar arriba.
- `expresion-celebracion.png` — Celebración: puños en alto.
- `expresion-orgullo.png` — Orgullo feliz: sonrisa satisfecha y confiada.
- `expresion-musculos.png` — La de músculos: flexionando los dos bíceps, con
  camiseta RONBO FIT.
- `expresion-frustracion.png` — Frustración: manos en la cabeza, dientes apretados.
- `expresion-molestia.png` — Molestia: mirada de reojo y brazos cruzados.
- `expresion-cansado.png` — Cansancio: bostezando, párpados caídos.
- `expresion-miedo.png` — Miedo simpático: manos en las mejillas, ojos enormes.
- `expresion-expectante.png` — Expectante: manos juntas, mirada de ilusión.
- `expresion-escuchando.png` — Escuchando: mano sobre el audífono, escucha
  atenta (Fase 6 de RONBO GO, 2026-12-27; su versión web es
  `web/escuchando.webp`).
- `expresion-consultando.png` — Consultando recursos: mirada baja sobre un
  libro abierto de páginas en blanco (Fase 6; versión web
  `web/consultando.webp`).
- `expresion-aclaracion.png` — Pidiendo aclaración: una ceja levantada, boca
  entreabierta y palma hacia arriba en gesto de pregunta (Fase 6; versión
  web `web/aclaracion.webp`).
- `expresion-sin-conexion.png` — Sin conexión: palma al frente en gesto
  sereno de «un momento» (Fase 6; versión web `web/sin-conexion.webp`).

**Versiones**

- `version-femenina.png` — La mascota en versión femenina (entrenadora, rastas
  largas, misma gorra y audífonos).
- `version-no-binaria.png` — La mascota en versión no binaria (rasgos neutros,
  rastas en moño alto, misma gorra y audífonos).

## Notas

- Estas 13 piezas están **guardadas para su implementación futura** en la app
  («los vamos a implementar luego», Ronald, 2026-11-05). Hoy **ninguna** de
  ellas está conectada a la app.
- El avatar **EN VIVO** es otro archivo y vive en la raíz del repositorio:
  `coach-virtual-avatar-comico.webp` (la reducción del `avatar-principal.png`
  de esta carpeta). Su URL pública es la que carga la app y **no puede
  cambiar**. También queda en la raíz `coach-virtual-avatar.webp`, la mascota
  anterior, conservada intacta.
- Los bytes de cada pieza se conservaron exactos al moverlas aquí (renombrados
  puros de git; md5 verificados contra el informe de AUTH-262).
