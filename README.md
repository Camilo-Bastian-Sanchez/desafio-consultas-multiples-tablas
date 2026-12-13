# Desafío 3 - Consultas en Múltiples Tablas

**Desafío Latam** · Estudiante: Camilo Sánchez

Video: [Ver en YouTube]((https://youtu.be/Kt9PYYLS2ZA))

## Descripción

Base de datos de un blog con tres tablas relacionadas: `usuarios`, `posts` y `comentarios`. A partir de ellas se responden 10 requerimientos cruzando información con JOIN en PostgreSQL.

## Requerimientos

1. Setup: creación de la base de datos, las tablas y los datos
2. Usuarios junto a sus posts (`INNER JOIN`)
3. Posts de los administradores (`WHERE rol`)
4. Cantidad de posts por usuario (`LEFT JOIN` + `COUNT`)
5. Email del usuario con más posts
6. Fecha del último post de cada usuario (`MAX`)
7. Post con más comentarios
8. Posts con sus comentarios y el email de quien comentó
9. Último comentario de cada usuario (subconsulta)
10. Usuarios sin comentarios (`HAVING`)

## Archivos

- `desafio3_camilo_sanchez_111.sql`: script completo, desde la creación de la base de datos hasta la última consulta.

## Cómo ejecutarlo

Desde SQL Shell (psql), después de ingresar con el usuario `postgres`, pegar las instrucciones del archivo en orden.

Hecho con PostgreSQL 18 en Windows.
