# 🚀 Sprint 2 – Construcción final del proyecto web

## 🎯 Objetivo
Desarrollar y publicar el sitio web completo de la tienda, con frontend navegable, validaciones, backend funcional y colaboración activa del equipo.
  

---

## 📌 Requisitos del Sprint 2

### 🔹 Frontend
- Sitio navegable con estructura HTML semántica
- Estilos aplicados con CSS y Bootstrap
- Páginas mínimas requeridas:
  - Home
  - Quiénes somos
  - Contacto
  - Galería de productos/servicios (mínimo 4 elementos con descripción)
- Incorporación de favicon

### ✅ Validaciones HTML
- Uso de etiquetas semánticas (`<header>`, `<main>`, `<section>`, etc.)
- Inputs con `type="text"`, `email`, `number`, `date`, `select`
- Atributos `maxlength`, `minlength`, `min`, `max` aplicados según campo
- Validación de DNI: `MIN=1000000`, `MAX=99999999`

### 🧠 Validaciones JavaScript
- **Login**: validación de usuario y contraseña hardcodeados → navegación a landing page
- **Registro**: validación de coincidencia entre contraseña y reingreso → navegación a login
- Mensajes personalizados al usuario

### 📬 Formulario de contacto
- Envío a correo definido por el grupo mediante servicio SMTP
- Validación de campos obligatorios

### 📊 Validaciones externas
- HTML y CSS validados en:
  - [W3C HTML Validator](https://validator.w3.org/)
  - [W3C CSS Validator](https://jigsaw.w3.org/css-validator/)
- Lighthouse: accesibilidad, rendimiento, buenas prácticas

### 🚀 Producción
- Subida del frontend a:
  - GitHub Pages / GitHub Actions
  - Hosting remoto (si aplica)

---
  

## 🧩 Backend

### 🗃️ Base de datos
- Script de creación de la base de datos entregado
- Tablas con relaciones claras (productos, usuarios, pedidos, etc.)

### 🧪 Funcionalidades mínimas
- CRUD de productos o servicios (mínimo 1 en Python)
- Listado de productos por consola
- Consulta con `JOIN` entre tablas

### 📄 Modelo de Caso de Uso
- Documentación de cada módulo funcional
- Separación por rol (cliente, vendedor, admin) 

---

## 📊 Historias de Usuario – Sprint 2

| ID   | Historia de Usuario                                                         | Prioridad | Criterio de aceptación                                      |
|------|------------------------------------------------------------------------------|-----------|-------------------------------------------------------------|
| US07  | Como cliente quiero agregar productos al carrito.                                   | Alta      | El carrito muestra listado, cantidades y total.                                       |
| US08  | Como cliente quiero confirmar mi pedido.                                            | Alta      | El sistema guarda pedido en la BD y muestra confirmación. 
| US10  | Como vendedor quiero dar de alta productos.                                         | Alta      | Se puede crear producto con nombre, precio, stock, descripción e imagen.              |
| US11  | Como vendedor quiero editar productos.                                              | Alta      | El sistema permite modificar datos de productos existentes.                           |
| US12  | Como vendedor quiero eliminar productos.                                            | Alta      | Se puede eliminar productos y se reflejan en el catálogo.                             |
| US13  | Como vendedor quiero gestionar el stock de mis productos.                          | Media     | Se pueden actualizar existencias.                                                     |
| US18 | Como visitante quiero que los formularios validen correctamente mis datos            | Alta      | Los formularios aplican validaciones HTML5 y JavaScript (min, max, email, password).    |
| US19 | Como cliente quiero que el formulario de contacto me permita enviar mensajes al club | Media     | El formulario se conecta a un correo definido (SMTP) y confirma al usuario el envío.    |
| US20 | Como administrador quiero que el sitio esté publicado en GitHub Pages                | Alta      | El sitio está desplegado en GitHub Pages y es accesible públicamente. 

---

## 📋 Sprint Backlog – Sprint 2


### 🔹 Frontend
- TK16: Maquetar página Quiénes somos.
- TK17: Agregar favicon y aplicar etiquetas HTML semánticas.
- TK18: Crear formulario de login y registro con validaciones HTML/JS.
- TK19: Validar credenciales en login con JS (hardcodeado).
- TK20: Validar contraseñas coincidentes en registro con JS.
- TK21: Implementar formulario de contacto con envío a correo vía SMTP.
- TK22: Validar sitio con W3C y Lighthouse.
- TK23: Subir frontend a GitHub Pages.


### 🔹 Backend
- TK24: Crear base de datos en MySQL y subir script.sql.
- TK25: Implementar CRUD de productos (alta, baja, edición, listado).
- TK26: Mostrar listado de productos con consulta JOIN.

### 🔹 Documentación
- TK27: Redacción de estructura de carpetas en Wiki.  
 

---

## 📂 Entregables del Sprint 2

- Sitio web navegable con estructura HTML semántica
- Formularios funcionales con validaciones HTML y JS
- Script de base de datos en formato `.sql`
- CRUD de productos funcional en Python
- Wiki actualizada con estructura de carpetas y documentación técnica
- Sitio publicado en GitHub Pages o hosting remoto
- Código disponible en rama `main` con commits trazables


---

## ✅ Conclusión
Con este sprint se logra la primera versión funcional del sitio: un portal navegable, con interacción básica y un sistema de usuarios conectado a base de datos.  
