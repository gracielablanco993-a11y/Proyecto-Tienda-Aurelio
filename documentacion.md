# Documentación Tienda Aurelion

## 1. Tema, problema y solución

**Tema:** Venta de productos de almacén de barrio.

**Problema:** 
Disminución en los ingresos a causa de pérdida de clientes. 

**Solución:** 
Generar un programa de fidelización de clientes y optimizar el sistema de cobro para facilitar el pago.

Estrategia:
Realizar un programa en Python que transforme los datos de ventas y genere un csv procesado.
Utilizar esa fuente de datos en Power BI para generar dashboard de ventas para que el dueño pueda analizar las causa de las pérdida de clientes.

## 2. Dataset de referencia:
(fuente, definición, estructura, tipos y escala de medición)

**Fuentes**
4 hojas de cálculo provistas por Tienda Aurelion con información sobre sus operaciones de venta y clientes.

**Fuente:** 
Productos
**Definición:**
Tabla con información sobre los productos del almacén
**productos.xlsx** ~100 filas
| Campo            | Tipo | Escala   | 
|------------------|------|----------| 
| id_producto      | int  | Nominal  | 
| nombre_producto  | str  | Nominal  | 
| categoria        | str  | Nominal  | 
| precio_unitario  | int  | Nominal  |

**Fuente:** 
Clientes
**Definición:**
Tabla con información sobre los clientes del almacén
**clientes.xlsx** ~100 filas
| Campo            | Tipo | Escala   | 
|------------------|------|----------| 
| id_cliente       | int  | Nominal  | 
| nombre_cliente   | str  | Nominal  | 
| email            | str  | Nominal  | 
| ciudad           | str  | Nominal  |
| fecha_alta       | date | Nominal  |

**Fuente:** 
Ventas
**Definición:**
Tabla con información sobre las ventas del almacén
**ventas.xlsx** ~120 filas
| Campo            | Tipo | Escala   | 
|------------------|------|----------| 
| id_venta         | int  | Nominal  |
| fecha            | date | Nominal  |
| id_cliente       | int  | Nominal  | 
| nombre_cliente   | str  | Nominal  | 
| email            | str  | Nominal  | 
| medio_pago       | str  | Nominal  |

**Fuente:** 
Detalle_Ventas
**Definición:**
Tabla con información sobre el detalle de las ventas del almacén
**detalle_ventas.xlsx** ~343 filas
| Campo            | Tipo | Escala   | 
|------------------|------|----------| 
| id_venta         | int  | Nominal  |
| id_producto      | int  | Nominal  | 
| nombre_producto  | str  | Nominal  | 
| cantidad         | int  | Nominal  | 
| precio_unitario  | int  | Nominal  |
| importe          | int  | Nominal  |

## 3. Información, y pseudocódigo

### 3.1 Contenidos accesibles desde el menú

1. Tema, problema y solución.
2. Estructura por tabla. Columnas, tipo y escala de medición.
3. Pseudocódigo.
4. Diagrama de flujo.
5. Sugerencias y mejoras con Copilot.
6. Salir.

### 3.2 Pseudocódigo

```pseudocode
INICIO
     MOSTRAR  mensaje de bienvenida "..."
          solicitar nombre al usuario
     MOSTRAR menú
     PEDIR OPCION
     SI OPCION = 1
          MOSTRAR contenido opcion 1
          PREGUNTAR SI REGRESAR AL MENU
          SI RESPUESTA = s
               VOLVER A MENÚ
          SINO
               MOSTRAR mensaje de despedida
               ROMPER BUCLE
          FIN SI
     SINO SI OPCION = 2
          MOSTRAR contenido opcion 2...
          PREGUNTAR SI REGRESAR AL MENU
          SI RESPUESTA = s
               VOLVER A MENÚ
          SINO
               MOSTRAR mensaje de despedida
               ROMPER BUCLE
          FIN SI
     SINO SI OPCION = 6 
          MOSTRAR mensaje de despedida 
          ROMPER BUCLE
          FIN 
     SINO//se activa si obtener_opcion falló después de 3 intentos
          MOSTRAR mensaje demasiados intentos fallidos. Terminando programa.
          ROMPER BUCLE
     FIN SI
FIN PROGRAMA PRINCIPAL
```

## 4. Diagrama de flujo:

![Diagrama de Flujo](data/imagenes/Tienda_Aurelion.jpg)

## 5. Sugerencias y mejoras aplicadas con Copilot

- Separar la documentación en formato markdown.
- Separar el programa en funciones para mejorar la legibilidad y el orden del código.
- Agregar validaciones para evitar errores en las entradas de usuario.

## 6. Estadísticas descriptivas básicas calculadas

### Observaciones:

Columnas a eliminar:
- `nombre_producto_y`
- `email_y`
- `nombre_cliente_y`

Crear nuevas columnas a partir de la columna `fecha`:
- Mes
- Año
- Día de la semena

### Información de la tabla:
```
RangeIndex: 343 entries, 0 to 342
Data columns (total 14 columns):
    Column           Non-Null Count  Dtype 
---  ------           --------------  ----- 
 0   id_venta         343 non-null    int64 
 1   id_producto      343 non-null    int64 
 2   nombre_producto  343 non-null    object
 3   cantidad         343 non-null    int64 
 4   precio_unitario  343 non-null    int64 
 5   importe          343 non-null    int64 
 6   fecha            343 non-null    object
 7   id_cliente       343 non-null    int64 
 8   nombre_cliente   343 non-null    object
 9   email            343 non-null    object
 10  medio_pago       343 non-null    object
 11  ciudad           343 non-null    object
 12  fecha_alta       343 non-null    object
 13  categoria        343 non-null    object
dtypes: int64(6), object(8)
```
### Estadísticas descriptivas:

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>count</th>
      <th>mean</th>
      <th>std</th>
      <th>min</th>
      <th>25%</th>
      <th>50%</th>
      <th>75%</th>
      <th>max</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>precio_unitario</th>
      <td>343.0</td>
      <td>2654.495627</td>
      <td>1308.694720</td>
      <td>272.0</td>
      <td>1618.5</td>
      <td>2512.0</td>
      <td>3876.0</td>
      <td>4982.0</td>
    </tr>
    <tr>
      <th>cantidad</th>
      <td>343.0</td>
      <td>2.962099</td>
      <td>1.366375</td>
      <td>1.0</td>
      <td>2.0</td>
      <td>3.0</td>
      <td>4.0</td>
      <td>5.0</td>
    </tr>
    <tr>
      <th>importe</th>
      <td>343.0</td>
      <td>7730.078717</td>
      <td>5265.543077</td>
      <td>272.0</td>
      <td>3489.0</td>
      <td>6702.0</td>
      <td>10231.5</td>
      <td>24865.0</td>
    </tr>
    <tr>
      <th>medio_pago_enc</th>
      <td>343.0</td>
      <td>1.297376</td>
      <td>1.131251</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>2.0</td>
      <td>3.0</td>
    </tr>
    <tr>
      <th>categoria_enc</th>
      <td>343.0</td>
      <td>0.518950</td>
      <td>0.500371</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>1.0</td>
      <td>1.0</td>
    </tr>
    <tr>
      <th>ciudad_enc</th>
      <td>343.0</td>
      <td>2.504373</td>
      <td>1.683896</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>3.0</td>
      <td>4.0</td>
      <td>5.0</td>
    </tr>
  </tbody>
</table>
</div>

## 7. Identificación del tipo de distribución de variables
### Precio Unitario:
![Histograma Precio Unitario](data/imagenes/image.png)
#### Cantidad:
![Histograma Cantidad](data/imagenes/image-1.png)
#### Importe:
![Histograma Importe](data/imagenes/image-2.png)

Como podemos ver, el importe tiene una distribución asimétrica hacia la izquierda.

### Medio de pago:
![alt text](data/imagenes/image-3.png)
### Categoría:
![alt text](data/imagenes/image-4.png)
### Ciudad:
![alt text](data/imagenes/image-5.png)

## 8. Análisis de correlaciones entre variables principales

![alt text](data/imagenes/image-6.png)

El importe está correlacionado directamente con el precio y la cantidad, lo que tiene sentido ya que si aumenta el precio o la cantidad comprada, mayor va a ser el importe.
En general no podemos asegurar que el resto de las variables estén correlacionadas significativamente.

## 9. Detección de outliers

![alt text](data/imagenes/image-7.png)

![alt text](data/imagenes/image-8.png)

![alt text](data/imagenes/image-9.png)

El Boxplot de importe, demuestra que existen outliers, en este caso, valores muy altos > a 20.000.

Elegimos truncar los outliers para no afectar la correlacion con las otras variables.

## 10. Gráficos representativos e interpretación de resultados orientada al problema

### Distribución de categorías de productos vendidos
![alt text](data/imagenes/image-10.png)

Observamos que la mayor cantidad de ingresos provienen de la ciudad de Rio Cuarto, Alta Gracia y Córdoba. Deberia analizarse por que el consumo es más bajo en las ciudades de Carlos Paz, Mendiolaza y Villa María
### Cantidad de clientes por ciudad
![alt text](data/imagenes/image-11.png)

Con el grafico podemos ver que la disminucion de ingresos en estas ciudades está relacionado a una menor cantidad de clientes. Se podria pensar en alguna estrategia para poder conseguir mayor cantidad de clientes en las mismas.
### Cantidad de transacciones por medio de pago
![alt text](data/imagenes/image-12.png)
### Distribución de medios de pago
![alt text](data/imagenes/image-13.png)

La mayor cantidad de las ventas se realizan con efectivo por lo que se podria ofrecer descuentos con este medio de pago para aumentar las ventas.

## 11. Machine Learning - Objetivo:

### Objetivo: CLASIFICAR

Clasificar los tipos de clientes (potencial o regular) para ofrecerles promociones especificas y relevantes. Para ello elegimos un modelo de Clasificación binaria, ya que nos permitirá determinar a que grupo pertenece un nuevo cliente. Este modelo clasifica datos en dos categorías y asigna una probabilidad a cada clase (regular [1] o potencial [0])

Para este problema es necesario definir una lógica de ¿Que es un cliente potencial? y ¿Que es un cliente regular?

- **Cliente regular:** muchas compras hechas, visita la tienda con regularidad.
- **Cliente potencial:** como un cliente esporádico que puede llegar a convertirse en regular.

Creamos una columna "TipoCliente" basada en: Frecuencia, gasto promedio, antiguedad de compra y antiguedad del cliente
Si la frecuencia >= 2, gasto promedio > 25% (Q1) del Importe total, antiguedad de compra < a 75% y antiguedad del cliente >= a 25%, entonces es un cliente regular (1), sino potencial (0)

## 12. Entradas X

- Antiguedad_Ultima_Compra
- Gasto_Promedio_Visita
- Antiguedad_Cliente
- Frecuencia
- ticket_promedio_cliente
- rotacion_producto_historica
- relacion_precio_categoria
- medio_pago_efectivo
- medio_pago_qr
- medio_pago_tarjeta
- medio_pago_transferencia
- ciudad_Alta Gracia
- ciudad_Carlos Pa
- ciudad_Cordoba
- ciudad_Mendiolaza
- ciudad_Rio Cuart
- ciudad_Villa Maria
- categoria_Alimentos
- categoria_Limpiez
- Antiguedad_Ultima_Compra
- Frecuencia
- Gasto_Promedio_Visita
- ticket_promedio_cliente
- Antiguedad_Cliente
- rotacion_producto_historica
- relacion_precio_categoria
- medio_pago_efectivo
- medio_pago_qr
- medio_pago_tarjeta
- medio_pago_transferencia
- ciudad_Alta Gracia
- ciudad_Carlos Paz
- ciudad_Cordoba
- ciudad_Mendiolaza
- ciudad_Rio Cuarto
- ciudad_Villa Maria
- categoria_Alimentos
- categoria_Limpieza

## 13. Salida Y

- TipoCliente (1 o 0)

## 14. Modelo Implementado

LogisticRegression

## 15. Métricas de evaluación

- Accuracy = 83.82 %
- Matriz de confusión:
  [[37  7]
  [ 4 20]]
- Error promedio = 16.17 %
- Classification report:
               precision    recall  f1-score   support

           0       0.90      0.84      0.87        44
           1       0.74      0.83      0.78        24

    accuracy                           0.84        68
   macro avg       0.82      0.84      0.83        68
weighted avg       0.85      0.84      0.84        68

