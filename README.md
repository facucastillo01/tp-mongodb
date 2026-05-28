TP MONGODB - Dashboard de Ventas con MongoDB, Node.js y Angular
Descripción del Proyecto

Este proyecto consiste en el desarrollo de un sistema fullstack conectado a MongoDB utilizando:

MongoDB Compass
Node.js
Express
Angular
Bootstrap

El objetivo principal fue crear un dashboard dinámico capaz de consultar información desde una base de datos MongoDB utilizando el Aggregation Framework y mostrar los resultados en una interfaz web desarrollada en Angular.

Tecnologías Utilizadas
Backend
Node.js
Express.js
MongoDB
Frontend
Angular
Bootstrap
Base de Datos
MongoDB Compass
Estructura del Proyecto
hardwareBD/
│
├── backend/
│   ├── server.js
│   ├── package.json
│
├── frontend/
│   ├── src/
│   ├── angular.json
│   ├── package.json
│
└── README.md
Base de Datos
Nombre de la Base
hardwareBD
Colección
ventas
Documentos Utilizados
[
  {
    "_id": 1,
    "producto": "SSD 1TB",
    "categoria": "Almacenamiento",
    "precio": 120,
    "cantidad": 2
  },
  {
    "_id": 2,
    "producto": "Memoria RAM 16GB",
    "categoria": "Memoria",
    "precio": 80,
    "cantidad": 4
  },
  {
    "_id": 3,
    "producto": "SSD 500GB",
    "categoria": "Almacenamiento",
    "precio": 70,
    "cantidad": 1
  },
  {
    "_id": 4,
    "producto": "Procesador i7",
    "categoria": "Procesadores",
    "precio": 350,
    "cantidad": 1
  }
]
Pipeline de Aggregation

El proyecto utiliza un pipeline de MongoDB para:

filtrar productos válidos
calcular recaudaciones
agrupar por categoría
calcular promedios
ordenar resultados
Pipeline Completo
[
  {
    "$match": {
      "precio": {
        "$gt": 0
      }
    }
  },
  {
    "$project": {
      "categoria": 1,
      "cantidad": 1,
      "recaudacionVenta": {
        "$multiply": ["$precio", "$cantidad"]
      }
    }
  },
  {
    "$group": {
      "_id": "$categoria",
      "totalRecaudado": {
        "$sum": "$recaudacionVenta"
      },
      "cantidadItems": {
        "$sum": "$cantidad"
      },
      "ticketPromedio": {
        "$avg": "$recaudacionVenta"
      }
    }
  },
  {
    "$match": {
      "totalRecaudado": {
        "$gt": 315
      }
    }
  },
  {
    "$sort": {
      "totalRecaudado": -1
    }
  }
]
Funcionamiento del Backend

El backend fue desarrollado con Express y se conecta a MongoDB utilizando el driver oficial.

Endpoint principal
GET /api/reporte-ventas

Este endpoint:

ejecuta el pipeline
obtiene los datos procesados
devuelve la información en formato JSON
Funcionamiento del Frontend

El frontend desarrollado en Angular consume la API REST creada en Express y muestra la información en una tabla responsive utilizando Bootstrap.

Información mostrada
Categoría
Total Recaudado
Cantidad de productos vendidos
Ticket promedio
Resultado Final

El sistema muestra correctamente las categorías que superan los 315 de recaudación:

Categoría	Total
Procesadores	350
Memoria	320
Ejecución del Proyecto
Backend

Ubicarse dentro de la carpeta backend y ejecutar:

node server.js
Frontend

Ubicarse dentro de la carpeta frontend y ejecutar:

npm start
URLs del Proyecto
Frontend
http://localhost:4200
Backend
http://localhost:3000/api/reporte-ventas
