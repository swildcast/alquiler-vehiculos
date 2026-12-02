# Plataforma de Alquiler de Vehículos

Proyecto final - Programación para Entornos Web II
Estudiante: Santiago Lince

## Funcionalidades
1. Registro de clientes.
2. Inicio de sesión.
3. Catálogo de vehículos.
4. Filtros por marca, precio, tipo y características.
5. Consulta de disponibilidad.
6. Reserva de vehículos.
7. Cálculo automático del costo del alquiler.
8. Historial de alquileres.
9. Gestión de vehículos por parte del administrador.
10. Panel con estadísticas de alquileres.

## Tecnologías
- HTML5
- CSS3
- JavaScript
- Node.js
- Express.js
- PostgreSQL + Sequelize (ORM)
- JWT + bcryptjs (autenticación)
- Git/GitHub

## Cómo ejecutarlo

Requisitos: Node.js 18 o superior y PostgreSQL corriendo en local.

1. Instalar dependencias:
   ```bash
   npm install
   ```
2. Crear la base de datos vacía en PostgreSQL (el nombre debe coincidir con `DB_NAME`):
   ```sql
   CREATE DATABASE alquileres_db;
   ```
3. Copiar `.env.example` a `.env` y poner la contraseña de PostgreSQL y un `JWT_SECRET` propio.
   El archivo `.env` no se sube a Git.
4. Cargar datos de prueba (crea las tablas, usuarios y vehículos de ejemplo):
   ```bash
   npm run seed
   ```
5. Arrancar la API en http://localhost:3000:
   ```bash
   npm start
   ```
6. Abrir `frontend/login.html` en el navegador (por ejemplo con la extensión Live Server de VS Code).

Usuarios de prueba que crea el seed:

| Rol | Correo | Contraseña |
|---|---|---|
| Cliente | ana.torres@drivenow.com | cliente123 |
| Administrador | admin@drivenow.com | admin123 |

Nota: `database/bd_alquiler.sql` es el esquema inicial en sintaxis MySQL y ya no se usa.
Las tablas las crea Sequelize (`sequelize.sync()`) al correr el seed o la API.
