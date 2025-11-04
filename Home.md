# 1. Introducción
## 1.1 Objetivo
El propósito de este documento es especificar los requisitos del sistema “Plataforma de Pedidos para un Restaurante”. Este software permitirá a los clientes realizar pedidos en línea, personalizar sus órdenes, elegir entre recoger o recibir a domicilio, y realizar pagos por diversos métodos.
También ofrecerá a los administradores herramientas para gestionar pedidos, actualizar el menú, controlar el inventario y generar reportes de ventas y fidelización.
________________________________________
## 1.2 Convenciones del Documento
•	RF: Requisito funcional.
•	RNF: Requisito no funcional.
•	El texto clave se presenta en negrita.
________________________________________
## 1.3 Destinatarios y Sugerencias de Lectura
Este documento está dirigido a:
•	Clientes del restaurante: usuarios finales que realizarán pedidos.
•	Personal administrativo y de cocina: encargados de gestionar y procesar los pedidos.
•	Equipo de desarrollo: diseñadores, programadores y testers que implementarán el sistema.
•	Gerencia: interesados en los reportes y funcionamiento general del sistema.
________________________________________
## 1.4 Ámbito del Producto
La plataforma permitirá:
•	Realizar pedidos personalizados de comida.
•	Consultar el estado del pedido en tiempo real.
•	Elegir entre recoger o entrega a domicilio.
•	Realizar pagos electrónicos o en efectivo.
•	Obtener puntos de fidelización por compras.
•	Generar reportes de ventas y control de inventario.
El objetivo principal es digitalizar y optimizar el proceso de pedidos, mejorar la experiencia del cliente y reducir errores en la toma de órdenes.
________________________________________
## 1.5 Referencias
•	Plantilla IEEE SRS – Karl Wiegers (1999).
•	Entrevista con el cliente (levantamiento de requerimientos).
________________________________________
# 2. Descripción general
## 2.1 Perspectiva del producto
La plataforma reemplaza el sistema manual o telefónico de pedidos. Será una aplicación web responsive (usable en PC y móviles), con roles diferenciados:
•	Clientes: realizan pedidos y consultan su estado.
•	Empleados: gestionan la preparación y entrega.
•	Administrador: controla el menú, precios, inventario y reportes.
El sistema se conectará a una base de datos central donde se almacenarán los pedidos, usuarios y productos.
________________________________________
## 2.2 Funciones del producto
Principales funciones del sistema:
•	Registro e inicio de sesión (correo, teléfono, redes sociales).
•	Búsqueda y selección de productos del menú.
•	Personalización de pedidos (ingredientes, tamaños, bebidas).
•	Carrito de compras con resumen y confirmación.
•	Selección de método de pago (tarjeta, PSE, efectivo, billeteras).
•	Elección de modalidad (recoger o domicilio).
•	Notificaciones y seguimiento del estado del pedido.
•	Sistema de puntos por compras.
•	Gestión de pedidos y reportes administrativos.
________________________________________
## 2.3 Clases y características de los usuarios

| Tipo de Usuario | Descripcion | Funciones Principales |
|-------------------------------------------------------|
| Cliente | Persona que realiza pedidos | Crear cuenta, hacer pedido, pagar, calificar servicio |

