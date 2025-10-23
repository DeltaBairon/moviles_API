# 📘 Actividad Evaluable 4


---

## 🧾 Descripción

Actividad para desarrollar en grupo, pero en la plataforma se debe entregar de forma individual.  
**Tema:** Creación de una API RESTful con Node.js, Docker y SQLite.

---

## 🔹 1. Introducción

Esta actividad tiene como objetivo principal guiar a los estudiantes en el desarrollo de una **API RESTful completa** utilizando **Node.js** y el framework **Express**.  
La API será empaquetada en un entorno de contenedores con **Docker** para asegurar su portabilidad y consistencia, y utilizará una base de datos **SQLite** para la persistencia de datos.

La API desarrollada servirá como el **backend para una aplicación móvil**, gestionando las entidades clave del negocio:
```
Usuarios, Productos, Clases, Agenda y Facturación
```

Estas entidades son un ejemplo que puede adaptarse al proyecto de la aplicación móvil.

---

## 🎯 Objetivos de Aprendizaje

Con este ejercicio, el estudiante deberá lograr:

```
✅ Aplicar conceptos de desarrollo backend: Crear una API RESTful robusta con Node.js y Express, implementando operaciones CRUD.
✅ Implementar persistencia de datos con SQLite usando Sequelize.
✅ Utilizar Docker para aislar entornos de desarrollo.
✅ Aplicar buenas prácticas: estructura modular, uso de variables de entorno y configuración segura.
```

---

## ⚙️ Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

```
🔸 Node.js y npm (versión LTS) → https://nodejs.org
🔸 Docker Desktop (Windows/macOS) o Docker Engine (Linux) → https://www.docker.com
🔸 Editor de código (VS Code, Sublime Text, etc.)
🔸 Cliente de API (Postman o Insomnia)
```

---

## 🧩 2. Desarrollo de la Actividad — Paso a Paso

### 🐳 Paso 1: Instalar y Configurar Docker

1️⃣ Instalar Docker  
```
# Windows/macOS:
Descarga e instala Docker Desktop desde el sitio oficial.

# Linux (Ubuntu/Debian):
sudo apt-get update
sudo apt-get install docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

2️⃣ Verificar instalación  
```
docker --version
docker run hello-world
```

---

### 🟢 Paso 2: Configurar el Proyecto Node.js

1️⃣ Crear estructura básica  
```
mkdir mobile-api-project
cd mobile-api-project
npm init -y
```

2️⃣ Instalar dependencias  
```
npm install express sqlite3 sequelize cors
npm install nodemon --save-dev
```

3️⃣ Estructura de archivos recomendada  
```
mobile-api-project/
├── Dockerfile
├── docker-compose.yml
├── package.json
└── src/
    ├── app.js                  # Punto de entrada principal
    ├── database/
    │   └── connection.js       # Configuración Sequelize
    ├── models/
    │   ├── User.js
    │   ├── Product.js
    │   ├── Class.js
    │   └── ...etc
    ├── controllers/
    │   ├── userController.js
    │   ├── productController.js
    │   └── ...etc
    └── routes/
        ├── userRoutes.js
        ├── productRoutes.js
        └── ...etc
database.sqlite                  # Se crea automáticamente
```

---

### 🗄️ Paso 3: Configurar la Base de Datos y los Modelos

📁 Archivo: `src/database/connection.js`
```js
const { Sequelize } = require('sequelize');
const path = require('path');

const storagePath = path.join(__dirname, '../../database.sqlite');

const sequelize = new Sequelize({
  dialect: 'sqlite',
  storage: storagePath,
  logging: console.log // Muestra las consultas SQL (útil para depurar)
});

module.exports = sequelize;
```

📁 Modelo: `src/models/Product.js`
```js
const { DataTypes } = require('sequelize');
const sequelize = require('../database/connection');

const Product = sequelize.define('Product', {
  name: {
    type: DataTypes.STRING,
    allowNull: false
  },
  price: {
    type: DataTypes.FLOAT,
    allowNull: false
  },
  description: {
    type: DataTypes.TEXT
  },
  stock: {
    type: DataTypes.INTEGER,
    defaultValue: 0
  }
}, {
  timestamps: true
});

module.exports = Product;
```

💡 Crea también los modelos:
```
User.js, Class.js, Agenda.js, Facturacion.js
```
siguiendo el mismo patrón anterior.

---

### 🔄 Paso 4: Implementar la Lógica de la API (Controladores y Rutas)

📁 Archivo: `src/controllers/productController.js`
```js
const Product = require('../models/Product');

// OBTENER TODOS los productos
exports.getAllProducts = async (req, res) => {
  try {
    const products = await Product.findAll();
    res.status(200).json(products);
  } catch (error) {
    res.status(500).json({ 
      message: 'Error al obtener los productos',
      error: error.message 
    });
  }
};

// OBTENER producto por ID
exports.getProductById = async (req, res) => {
  try {
    const product = await Product.findByPk(req.params.id);
    if (product) {
      res.status(200).json(product);
    } else {
      res.status(404).json({ message: 'Producto no encontrado' });
    }
  } catch (error) {
    res.status(500).json({ 
      message: 'Error al obtener el producto',
      error: error.message 
    });
  }
};

// CREAR nuevo producto
exports.createProduct = async (req, res) => {
  try {
    const newProduct = await Product.create(req.body);
    res.status(201).json(newProduct);
  } catch (error) {
    res.status(500).json({ 
      message: 'Error al crear el producto',
      error: error.message 
    });
  }
};
```

---

📦 **Siguientes pasos:**
- Replica esta misma estructura para las demás entidades.  
- Configura las rutas (`src/routes/productRoutes.js`).  
- Ejecuta y prueba los endpoints con Postman o Insomnia.  
- Contenedoriza la app con **Dockerfile** y **docker-compose.yml**.

---

🧠 **Resultado Esperado:**
Una **API RESTful funcional** con Node.js, SQLite y Docker que gestione varias entidades y soporte operaciones CRUD completas.
```
