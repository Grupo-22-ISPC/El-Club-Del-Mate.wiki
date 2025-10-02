# 📋 Product Backlog – Club del Mate (Completo)

El **Product Backlog** contiene todas las historias de usuario del proyecto.  
Cada sprint selecciona un subconjunto priorizado de estas historias.  

---

## 🎯 Historias de Usuario

# 📋 Product Backlog – Club del Mate (Completo)

| ID    | Historia de Usuario                                                                 | Prioridad | Criterio de aceptación                                                                 |
|-------|--------------------------------------------------------------------------------------|-----------|----------------------------------------------------------------------------------------|
| US01  | Como visitante quiero navegar entre páginas para conocer el club.                  | Alta      | Existe un menú responsive con acceso a Home, Productos y Contacto.                    |
| US02  | Como visitante quiero ver una galería de productos para explorar lo que ofrece el club. | Alta      | Cards con imagen, nombre y descripción.                                               |
| US03  | Como visitante quiero acceder a un formulario de contacto.                         | Alta      | El formulario valida campos obligatorios (nombre, email, mensaje).                    |
| US04  | Como cliente quiero registrarme en el sistema para comprar productos.              | Alta      | Registro guarda datos en MySQL con validación de email único.                         |
| US05  | Como cliente quiero iniciar sesión para acceder a mi perfil y pedidos.             | Alta      | Login valida credenciales en la BD.                                                   |
| US06  | Como cliente quiero editar mi perfil.                                               | Media     | El sistema permite cambiar nombre, contraseña o dirección.                            |
| US07  | Como cliente quiero agregar productos al carrito.                                   | Alta      | El carrito muestra listado, cantidades y total.                                       |
| US08  | Como cliente quiero confirmar mi pedido.                                            | Alta      | El sistema guarda pedido en la BD y muestra confirmación.                             |
| US09  | Como cliente quiero consultar mi historial de pedidos.                              | Media     | Se muestra lista con fecha, productos y estado del pedido.                            |
| US10  | Como vendedor quiero dar de alta productos.                                         | Alta      | Se puede crear producto con nombre, precio, stock, descripción e imagen.              |
| US11  | Como vendedor quiero editar productos.                                              | Alta      | El sistema permite modificar datos de productos existentes.                           |
| US12  | Como vendedor quiero eliminar productos.                                            | Alta      | Se puede eliminar productos y se reflejan en el catálogo.                             |
| US13  | Como vendedor quiero gestionar el stock de mis productos.                          | Media     | Se pueden actualizar existencias.                                                     |
| US14  | Como administrador quiero listar usuarios.                                          | Alta      | El admin accede a la lista de todos los usuarios registrados.                         |
| US15  | Como administrador quiero asignar roles (cliente, vendedor, admin).                | Alta      | El admin puede cambiar rol desde un panel de gestión.                                 |
| US16  | Como administrador quiero eliminar usuarios.                                        | Alta      | El sistema elimina usuarios y los desactiva de la BD.
| US17  | Como visitante quiero validar mis credenciales con JavaScript para acceder al sitio. | Alta      | El sistema aplica validaciones JS antes de enviar el formulario de login.             |
| US18 | Como visitante quiero que los formularios validen correctamente mis datos            | Alta      | Los formularios aplican validaciones HTML5 y JavaScript (min, max, email, password).    |
| US19 | Como cliente quiero que el formulario de contacto me permita enviar mensajes al club | Media     | El formulario se conecta a un correo definido (SMTP) y confirma al usuario el envío.    |
| US20 | Como administrador quiero que el sitio esté publicado en GitHub Pages                | Alta      | El sitio está desplegado en GitHub Pages y es accesible públicamente.                   |                                 |
---

## 📊 Priorización
- **Alta:** Historias esenciales para la primera versión del sistema.  
- **Media:** Funcionalidades importantes pero no críticas en el arranque.  
- **Baja:** Mejoras o funcionalidades futuras.  

---

✍️ *Este backlog se actualiza a medida que avanzan los sprints. Cada Sprint Backlog toma tareas de aquí.*
