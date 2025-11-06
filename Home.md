# Especificación de requisitos de software (SRS)

Proyecto: Plataforma de Pedidos para un Restaurante

Versión: 1.0

Preparado por: Karen Valentina Arteaga Realpe

Fecha: 03 de Noviembre del 2025

# 1. Introducción
## 1.1 Objetivo
El propósito de este documento es especificar los requisitos del sistema “Plataforma de Pedidos para un Restaurante”. Este software permitirá a los clientes realizar pedidos en línea, personalizar sus órdenes, elegir entre recoger o recibir a domicilio, y realizar pagos por diversos métodos.
También ofrecerá a los administradores herramientas para gestionar pedidos, actualizar el menú, controlar el inventario y generar reportes de ventas y fidelización.

## 1.2 Convenciones del Documento
* RF: Requisito funcional.
* RNF: Requisito no funcional.
* El texto clave se presenta en negrita.

## 1.3 Destinatarios y Sugerencias de Lectura
Este documento está dirigido a:
* Clientes del restaurante: usuarios finales que realizarán pedidos.
* Personal administrativo y de cocina: encargados de gestionar y procesar los pedidos.
* Equipo de desarrollo: diseñadores, programadores y testers que implementarán el sistema.
* Gerencia: interesados en los reportes y funcionamiento general del sistema.

## 1.4 Ámbito del Producto
La plataforma permitirá:
* Realizar pedidos personalizados de comida.
* Consultar el estado del pedido en tiempo real.
* Elegir entre recoger o entrega a domicilio.
* Realizar pagos electrónicos o en efectivo.
* Obtener puntos de fidelización por compras.
* Generar reportes de ventas y control de inventario.
El objetivo principal es digitalizar y optimizar el proceso de pedidos, mejorar la experiencia del cliente y reducir errores en la toma de órdenes.

## 1.5 Referencias
* Plantilla IEEE SRS – Karl Wiegers (1999).
[Template SRS.pdf](https://github.com/user-attachments/files/23322593/Template.SRS.pdf)
* Casos de uso
[Casos de uso.docx](https://github.com/user-attachments/files/23322600/Casos.de.uso.docx)
* Requerimientos funcionales y No funcionales
[Requerimientos Funcionales y No Funcionales.docx](https://github.com/user-attachments/files/23322607/Requerimientos.Funcionales.y.No.Funcionales.docx)
* Entrevista con el cliente (levantamiento de requerimientos).

# 2. Descripción general
## 2.1 Perspectiva del producto
La plataforma reemplaza el sistema manual o telefónico de pedidos. Será una aplicación web responsive (usable en PC y móviles), con roles diferenciados:
* Clientes: realizan pedidos y consultan su estado.
* Empleados: gestionan la preparación y entrega.
* Administrador: controla el menú, precios, inventario y reportes.
El sistema se conectará a una base de datos central donde se almacenarán los pedidos, usuarios y productos.
<img width="1024" height="1024" alt="Diagrama de contexto" src="https://github.com/user-attachments/assets/f43882d4-bf72-4c25-ae95-2e447b1d5e8f" />

## 2.2 Funciones del producto
Principales funciones del sistema:
* Registro e inicio de sesión (correo, teléfono, redes sociales).
* Búsqueda y selección de productos del menú.
* Personalización de pedidos (ingredientes, tamaños, bebidas).
* Carrito de compras con resumen y confirmación.
* Selección de método de pago (tarjeta, PSE, efectivo, billeteras).
* Elección de modalidad (recoger o domicilio).
* Notificaciones y seguimiento del estado del pedido.
* Sistema de puntos por compras.
* Gestión de pedidos y reportes administrativos.


![Diagrama de clases](https://github.com/user-attachments/assets/831c6f73-bd08-486d-a13d-732eb3551f12)

## 2.3 Clases y características de los usuarios

| Tipo de Usuario | Descripción | Funciones Principales
|:---|:---| :---|
| Cliente | Persona que realiza pedidos | Crear cuenta, hacer pedido, pagar, calificar servicio |
| Empleado | Personal de cocina o entrega | Actualizar estado del pedido |
| Administrador | Encargado del restaurante | Gestionar menú, precios, reportes y usuarios |

## 2.5 Restricciones de diseño e implementación
* Cumplimiento con la normativa PCI-DSS para pagos seguros.
* Sistema operativo multiplataforma.
* Interfaz accesible según buenas prácticas de usabilidad (WCAG).
* Disponibilidad 24/7 con mantenimiento nocturno.
* Respuesta < 3 segundos para operaciones principales.

## 2.6 Documentación para el usuario
* Se entregará la siguiente documentación:
* Manual de usuario para clientes (uso básico del portal).
* Guía rápida para empleados sobre la gestión de pedidos.
* Manual administrativo para reportes y configuración.
* Tutorial interactivo en la interfaz web.

## 2.7 Supuestos y dependencias
Supuestos:
* Los clientes cuentan con conexión a internet y un dispositivo compatible.
* El restaurante dispone de personal para la entrega y cocina.
* Los métodos de pago externos (PSE, Nequi, Daviplata) funcionan correctamente.
Dependencias:
* Servicios de correo electrónico para notificaciones.
* Pasarelas de pago externas.
* API de mapas para calcular direcciones de entrega.

# 3. Requisitos de interfaz externa
## 3.1 Interfaces de usuario
* Interfaz intuitiva y responsive (adaptable a móviles y PC).
* Pantallas principales:
  * Página de inicio con menú y login.
  * Catálogo de productos con filtros.
  * Carrito de compras.
  * Estado del pedido en tiempo real.
  * Panel de administrador y reportes.
<img width="1344" height="768" alt="Paleta de colores" src="https://github.com/user-attachments/assets/435e1c3c-a8c7-43e8-9156-de1c724399d4" />

## 3.2 Interfaces de hardware
* No requiere hardware especial, solo un dispositivo con conexión a internet.
* Compatible con pantallas táctiles (móviles o tablets).
## 3.3 Interfaces de software
* Integración con:
  * Pasarelas de pago: PSE, Nequi, Daviplata.
  * Correo electrónico (para notificaciones).
  * API de mapas para ubicación de pedidos.
  * Base de datos para usuarios, pedidos y productos.
## 3.4 Interfaces de comunicaciones
* Comunicación mediante HTTP/HTTPS.
* Envío de notificaciones por correo electrónico y alertas web.
* Cifrado de datos sensibles mediante SSL/TLS.
* Copias de seguridad automáticas diarias.

# 4. Características del sistema
## 4.1 Registro e inicio de sesión de usuarios
### 4.1.1 Módulo de Gestión de Usuarios

Objetivo: Registro, inicio de sesión y administración de cuentas de usuario (clientes, empleados y administrador).
| Código | Título |
|--------|--------|
| [HU001](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/1) | Registro de Usuario |
| [HU002](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/2) | Inicio de Sesión |

### 4.1.2 Módulo de Pedidos

Objetivo: Permitir la gestión completa de los pedidos del cliente (creación, personalización, modificación, pago y seguimiento).
| Código | Título |
|--------|--------|
| [HU003](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/3) | Realizar Pedido |
| [HU004](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/4) | Personalizar Pedido |
| [HU005](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/5) | Confirmas Pedido |
| [HU006](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/6) | Cancelar Pedido |
| [HU007](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/7) | Consultar Estado del Pedido |

### 4.1.3 Módulo de Pagos y Facturación

Objetivo: Gestionar el proceso de pago y generar comprobantes automáticos.
| Código | Título |
|--------|--------|
| [HU008](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/8) | Proceso Pago |
| [HU009](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/9) | Generar Factura Electrónica |

### 4.1.4 Módulo de Fidelización

Objetivo: Recompensar la lealtad de los clientes mediante un sistema de puntos acumulables por compra, que puedan canjearse por descuentos o beneficios.
| Código | Título |
|--------|--------|
| [HU010](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/10) | Sistema de Puntos |

### 4.1.5 Módulo de Administración

Objetivo: Permitir al administrador gestionar el menú, precios, productos y generar reportes de ventas y clientes frecuentes.
| Código | Título |
|--------|--------|
| [HU011](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/11) | Gestión del Menú |
| [HU012](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/12) | Generación de Reportes |

### 4.1.6 Módulo de Comunicación y Notificaciones

Objetivo: Mantener informados a los clientes sobre el estado de sus pedidos mediante notificaciones automáticas y alertas dentro de la plataforma.
| Código | Título |
|--------|--------|
| [HU013](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/13) | Envió de Notificaciones |

### 4.1.7 Módulo de Reseñas y Calificaciones

Objetivo: Permitir que los clientes califiquen sus pedidos y dejen comentarios sobre los productos y el servicio recibido.
| Código | Título |
|--------|--------|
| [HU014](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-20ValentinaArt/issues/14) | Calificación del Pedido |





