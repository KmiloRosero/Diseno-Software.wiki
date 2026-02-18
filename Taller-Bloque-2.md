Gestión de pedidos en una cafetería universitaria digital
# Actividad 1
<img width="1013" height="893" alt="image" src="https://github.com/user-attachments/assets/69d7da7c-d3a9-4908-8426-8aa31f970ead" />

# Actividad 2
<img width="1455" height="188" alt="image" src="https://github.com/user-attachments/assets/0ee12b32-e656-4ef6-be4e-4b6693832d04" />


# Avtividad 3
<img width="1496" height="242" alt="image" src="https://github.com/user-attachments/assets/705f9fc5-8438-4ec5-b61f-ec28654fd6aa" />
<img width="1150" height="233" alt="image" src="https://github.com/user-attachments/assets/504c78d3-2694-4f91-ae4e-ba71517deaa5" />

# Actividad 4 

## — Aplicación de Principios de Diseño de Software
**Sistema: Gestión de Pedidos en una Cafetería Universitaria Digital**

### **Flexibilidad del diseño**

El sistema ha sido diseñado bajo un esquema modular que facilita la incorporación de cambios sin afectar el funcionamiento global. Por ejemplo, es posible actualizar el menú, modificar precios o agregar nuevas categorías de productos directamente desde el módulo de Administración, sin necesidad de intervenir en los módulos de Pedidos o Pagos. De igual manera, la integración de nuevos métodos de pago puede realizarse añadiendo configuraciones al módulo de Pagos sin alterar la lógica de los demás componentes del sistema.

### **Facilidad para realizar pruebas**

Gracias a la separación clara entre módulos, cada componente puede ser probado de forma independiente. El módulo de Pagos, por ejemplo, puede validarse con transacciones simuladas sin requerir que el módulo de Cocina esté operativo. Esto reduce significativamente el tiempo de detección de errores y permite realizar pruebas unitarias e integración de manera controlada y ordenada.

### **Reutilización de componentes**

El módulo de Notificaciones constituye un claro ejemplo de reutilización, ya que opera como un servicio compartido que atiende tanto al cliente —informándole sobre el estado de su pedido— como al personal de cocina —alertándole sobre nuevos pedidos entrantes—. De forma similar, el módulo de Usuarios centraliza la autenticación y gestión de perfiles, siendo consumido por múltiples módulos sin necesidad de duplicar lógica.

### **Escalabilidad hacia múltiples sedes**

En caso de que el sistema crezca para operar en varias sedes universitarias, la arquitectura modular lo soportaría con ajustes controlados. Se requeriría incorporar un módulo de Sedes que filtre la información según la ubicación del usuario, y la base de datos podría escalarse mediante técnicas de particionamiento o replicación. El backend, al estar estructurado como una API REST, permitiría atender múltiples sedes de forma centralizada sin rediseñar el sistema desde cero.

# Actividad 5
<img width="791" height="751" alt="image" src="https://github.com/user-attachments/assets/c8172ce1-c44d-4f98-a460-8ebe08057ef0" />
