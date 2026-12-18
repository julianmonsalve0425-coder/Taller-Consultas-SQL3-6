# Taller de Consultas SQL (Niveles 3 - 6)

Repositorio con los scripts y entregables del taller práctico de consultas SQL sobre la base de datos `EmpresaDB` (tablas `Departamento` y `Empleado`).

## Contenido

- [`script_DB_tablas.sql`](./script_DB_tablas.sql): Creación de la base de datos `EmpresaDB`, tablas (`Departamento` y `Empleado`) e inserción de datos iniciales (6 departamentos y 20 empleados).
- [`script_consultas.sql`](./script_consultas.sql): Solución de las 19 consultas organizadas por nivel de dificultad.
- [`Julian Monsalve Taller_Consultas_SQL_3-6.pdf`](./Julian%20Monsalve%20Taller_Consultas_SQL_3-6.pdf): Documento del taller con los enunciados y resultados.

## Temas cubiertos

- **Nivel 3 — Funciones de agregación:** `AVG`, `MAX`, `MIN`, `COUNT`, `SUM`.
- **Nivel 4 — Agrupación:** `GROUP BY` y filtrado de grupos con `HAVING`.
- **Nivel 5 — Joins:** `INNER JOIN`, `LEFT JOIN`, filtros con `LIKE` y ordenamiento (`ORDER BY`).
- **Nivel 6 — Subconsultas:** Subconsultas escalares, correlacionadas y en cláusula `HAVING`.

## Cómo ejecutarlo

1. Abre tu gestor de base de datos (MySQL / MariaDB).
2. Ejecuta primero [`script_DB_tablas.sql`](./script_DB_tablas.sql) para crear la base de datos y cargar los datos de prueba.
3. Ejecuta [`script_consultas.sql`](./script_consultas.sql) para probar las consultas.
