# Modelo de costeo de producción · Panadería de Medellín

**Freelance · jul–oct 2026 · Excel + Power BI** · 📄 [Caso en PDF (ES)](Caso_Costeo_Panaderia_ES.pdf) · [Case study (EN)](Case_Study_Bakery_Costing_EN.pdf)

![Antes y después](imagenes/Antes_Despues_ES.png)

## Contexto
Panadería y cafetería de Medellín con planta de producción propia y puntos de venta (3 sedes: una planta y dos puntos de venta). Necesitaba saber cuánto le cuesta realmente producir cada producto.

## Problema
El libro de costos recibido (enero 2026) tenía **68 hojas**, **4.307 celdas con error** (#N/A, #REF!, #DIV/0!), una base de **563 insumos** con duplicados y nombres distintos para el mismo insumo, y hojas de otras líneas de negocio mezcladas. Los costos no eran confiables ni se actualizaban al cambiar los precios.

## Objetivo
Entregar el costo unitario actualizado de cada producto, a precios vigentes, como base para revisar precios de venta y márgenes.

## Qué hice
1. Levanté consumos reales de materiales y volúmenes de producción con el propietario, la cocina y la planta.
2. Limpié la base de insumos (563 → 182) y creé una tabla de equivalencias para unificar nombres.
3. Reconstruí las recetas estándar de 78 productos: peso por porción, porciones por tanda, mano de obra y horno como costo por minuto.
4. Armé un resumen por sede con costo por porción, precio de venta y margen, que se recalcula solo cuando cambia un precio.
5. Para este portafolio, pasé el modelo a tablas (Recursos, Productos, Recetas, Costos) y construí un dashboard en Power BI.

| Antes | Después |
|---|---|
| 68 hojas | 8 hojas |
| 4.307 celdas con error | 0 |
| 563 filas de insumos con duplicados | 182 insumos limpios |
| Productos dispersos en hojas sueltas | 78 productos en 3 sedes |

## Dashboard (Power BI)
![Resumen](imagenes/Dashboard_Resumen.png)
![Detalle](imagenes/Dashboard_Detalle.png)

En la página **Detalle**, al seleccionar un producto se ve su receta completa con el costo de cada ingrediente, la mano de obra y el horno.

## Hallazgos
- La **materia prima es ~81 % del costo**: el precio de los insumos es la principal palanca de margen.
- Los **sánduches** son la categoría de menor margen (~41 %); hojaldres y galletas, las de mayor margen.
- **Pan de chocolate y cocada morena** están muy por debajo del resto (<35 %). En el pan de chocolate, la cobertura de chocolate y las nueces son casi la mitad del costo.
- **4 productos** no tenían precio de venta registrado: quedaron señalados para completar.

## Archivos
- [`datos/Modelo_Costeo_Panaderia.xlsx`](datos/Modelo_Costeo_Panaderia.xlsx): modelo en tablas, listo para Power BI.
- [`dashboard/Dashboard_Costos_Panaderia.pbix`](dashboard/Dashboard_Costos_Panaderia.pbix): se abre con Power BI Desktop (gratis).

**Herramientas:** Excel (BUSCARV/INDEX-MATCH, SUMAR.SI.CONJUNTO, SI.ERROR, tablas, formato condicional) · Power BI (modelo de datos, DAX, segmentaciones, formato condicional).

> **Datos representativos:** la estructura del archivo, los productos y las cifras de antes/después son reales. Los costos, cantidades y precios se ajustaron para proteger la información del cliente. Las sedes se anonimizaron como Sede 1, 2 y 3 y no se incluye información de personal.
