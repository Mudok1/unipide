# UniPide · Prototipo v1.0

App de pedidos anticipados para la cafetería del campus: el estudiante elige, programa la hora de recogida en una franja con cupo, paga con Bre-B o en mostrador y recibe un aviso cuando su pedido está listo. La cafetería recibe los pedidos en un panel, confirma pagos y cambia su estado.

## Vistas

| Vista | Qué muestra |
|---|---|
| **Inicio** | Propuesta de valor, cómo funciona y metas del piloto |
| **Estudiante** | La app dentro de un celular, con una prueba guiada de 6 pasos |
| **Cafetería** | Tablero de pedidos por estado, menú con productos agotados y reporte de ventas |
| **En vivo** | Las dos apps lado a lado, para presentar |

## Cómo abrirlo

- **En línea:** con GitHub Pages activado, en `https://<usuario>.github.io/unipide/`.
- **En el computador:** doble clic en `index.html`. No necesita instalar nada.

## Notas

- Es un prototipo de demostración: el menú, los precios y los pedidos son de prueba y los pagos no mueven dinero.
- Los datos se guardan en el navegador (`localStorage`), así que cada persona ve sus propios pedidos. Abierto en dos pestañas del mismo navegador, el pedido aparece en el panel al instante.
- La versión 1.0 real usará Firebase (autenticación, Firestore y funciones en la nube) para sincronizar entre dispositivos.

## Equipo

Cristian Marín · Oscar Cadena · Francisco Miranda · Alejandro Mendivelso · Alejandra Chacón
