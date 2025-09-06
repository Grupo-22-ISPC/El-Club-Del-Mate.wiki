# 🚀 Sprint 1 – Maquetación Inicial + Backend Básico

## 🎯 Objetivo
Construir la **estructura inicial del sitio web** (mínimo 3 páginas navegables) y desarrollar el **backend básico de usuarios con roles y persistencia en MySQL**.  

---

## 📌 Requisitos del Sprint 1

### 🔹 Frontend
- Sitio web estático con **mínimo 3 páginas**:
  - Home / Landing Page.
  - Galería de Productos.
  - Contacto.
- Galería de productos con **cards** (imagen, nombre, descripción).  
- Formulario de contacto con **validación de campos obligatorios**.  
- Diseño **responsive** con HTML, CSS, JS y Bootstrap.  

### 🔹 Backend
- Registro e inicio de sesión en **Python** con conexión a **MySQL**.  
- **Roles de usuario**:  
  - Usuario → ver y editar perfil.  
  - Administrador → listar usuarios, cambiar rol y eliminar.  
- Modularización del código en Python (ej: `usuario.py`, `auth.py`).  
- Subida del **script.sql** con las tablas al repositorio.  

### 🔹 Documentación
- Describir estructura de carpetas del proyecto.  
- Instrucciones para ejecutar frontend y backend.  
- Actualizar Product Backlog y Sprint Backlog en la Wiki.  

---

## 📊 Historias de Usuario – Sprint 1

| ID   | Historia de Usuario                                                         | Prioridad | Criterio de aceptación                                      |
|------|------------------------------------------------------------------------------|-----------|-------------------------------------------------------------|
| US07 | Como visitante quiero navegar entre al menos 3 páginas para conocer el club. | Alta      | Existe un menú responsive con acceso a Home, Productos y Contacto. |
| US08 | Como visitante quiero ver una galería de productos.                          | Alta      | Cards con foto, nombre y descripción de cada producto.       |
| US09 | Como visitante quiero enviar un mensaje desde un formulario de contacto.     | Alta      | El formulario valida campos obligatorios (nombre, email, mensaje). |
| US10 | Como usuario quiero registrarme en el sistema.                               | Alta      | El registro guarda datos en la BD (MySQL).                  |
| US11 | Como usuario quiero iniciar sesión.                                          | Alta      | El login valida credenciales contra la BD.                  |
| US12 | Como administrador quiero listar y gestionar usuarios.                       | Media     | El admin puede cambiar rol o eliminar usuarios.             |

---

## 📋 Sprint Backlog – Sprint 1

### 🔹 Frontend
- TK06: Maquetación HTML de Home con historia del club. (Emilce)  
- TK07: Implementar galería de productos con Bootstrap. (Kevin)  
- TK08: Crear formulario de contacto con validación JS. (Martín)  
- TK09: Navbar responsive en todas las páginas. (Kevin)  

### 🔹 Backend
- TK10: Crear módulos en Python para usuarios (registro/login). (Gerardo)  
- TK11: Implementar persistencia con MySQL. (Gerardo / Martín)  
- TK12: Diferenciar roles y acceso (Usuario/Admin). (Gastón)  
- TK13: Subir `script.sql` con tablas al repositorio. (Gerardo)  

### 🔹 Documentación
- TK14: Redacción de estructura de carpetas en Wiki. (Gastón)  
- TK15: Instrucciones para ejecutar proyecto (README + Wiki). (Todo el equipo)  

---

## 📂 Entregables del Sprint 1
- Sitio web navegable con mínimo 3 páginas (Home, Productos, Contacto).  
- Galería de productos implementada con Bootstrap.  
- Formulario de contacto validado.  
- Backend con registro/login en Python y conexión MySQL.  
- Roles de usuario (Usuario / Admin) funcionando.  
- Script SQL subido a GitHub.  
- Documentación actualizada en Wiki.  

---

## ✅ Conclusión
Con este sprint se logra la primera versión funcional del sitio: un portal navegable, con interacción básica y un sistema de usuarios conectado a base de datos.  
