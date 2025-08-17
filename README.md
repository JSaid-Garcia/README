Este proyecto implementa una base de datos llamada DBA, diseñada para gestionar un sistema de ventas en el que se registran clientes, productos, categorías, pedidos y los detalles de cada pedido. La 
estructura incluye cinco tablas principales: Categorias, que almacena los diferentes tipos de productos; Productos, donde se registran los artículos junto con su precio y la categoría a la que pertenecen; 
Clientes, que contiene la información básica de cada comprador; Pedidos, en la que se guarda la compra realizada por un cliente con su respectiva fecha y total; y finalmente DetallePedido, que desglosa 
los productos incluidos en cada pedido, junto con la cantidad y el precio unitario.

A partir de esta estructura se desarrollaron diferentes elementos solicitados en la práctica. En primer lugar, se definieron funciones de usuario, como la que calcula el gasto total de un cliente a lo largo 
del tiempo o la que lista los pedidos según una categoría específica de productos. También se implementaron triggers, entre ellos uno que actualiza automáticamente el total de un pedido cuando se insertan 
registros en el detalle, y otro que evita la creación de pedidos con montos negativos.

En el apartado de consultas SQL, se elaboraron ejemplos que cubren agregaciones, subconsultas, condiciones con valores nulos y división relacional. Estas consultas permiten responder preguntas como: 
¿qué clientes han gastado más de cierto monto?, ¿cuántos productos se han vendido por categoría?, o ¿qué clientes han comprado todos los productos de una categoría determinada? El proyecto también incorpora 
vistas, como una que resume los datos de contacto de los clientes y otra materializada mediante índice que muestra las ventas diarias. En el bloque de seguridad, se configuraron logins, usuarios y roles
para diferenciar permisos de lectura y escritura, además de cifrar datos sensibles como los teléfonos de los clientes mediante llaves simétricas y certificados.

Para la auditoría, se creó una especificación a nivel de servidor y base de datos que registra operaciones de inserción, actualización y eliminación sobre la tabla de pedidos, 
almacenando los eventos en archivos para su revisión. Finalmente, se implementó un plan de respaldo y recuperación, con copias de seguridad completas, diferenciales y de log de transacciones, 
junto con los respectivos scripts de restauración.




