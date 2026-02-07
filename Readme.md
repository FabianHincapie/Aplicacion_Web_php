# APP – Proyecto PHP (MySQL)

Aplicación web desarrollada en **PHP** con conexión a **MySQL** (mysqli). Incluye script de instalación (`install.php`) para crear la tabla de usuarios y datos de prueba.

---

##  Dependencias / Requisitos

### Software
- **XAMPP** (incluye **Apache**, **MySQL** y **PHP**)  
  > Recomendado: PHP 7.4+ (funciona también en 8.x si el código es compatible)
- Navegador web (Chrome/Edge/Firefox)
- (Opcional) **Visual Studio Code**

### Extensiones PHP necesarias (normalmente vienen en XAMPP)
- `mysqli` (conexión a MySQL)
- `mbstring` (recomendado)
- `openssl` (recomendado)

---

##  Cómo ejecutar el proyecto (XAMPP)

### 1) Ubicar el proyecto en `htdocs`
Copia o clona el proyecto dentro de:

`C:\xampp\htdocs\APP`

> Si cambias el nombre de la carpeta, cambia `APP` por el nuevo nombre en las URLs.

---

### 2) Iniciar servicios
Abre **XAMPP Control Panel** y presiona **Start** en:
- **Apache**
- **MySQL**

---

### 3) Crear la base de datos
1. Abre phpMyAdmin:
   `http://localhost/phpmyadmin`
2. Clic en **Nueva**
3. Nombre de la BD:
   `cursophp`
4. Clic en **Crear**

---

### 4) Configurar conexión a BD
Edita el archivo:

`APP/includes/connect.php`

Asegúrate de que la conexión apunte a la BD `cursophp`:

```php
<?php
$db = mysqli_connect("localhost", "root", "", "cursophp");
mysqli_set_charset($db, "utf8");

if (!$db) {
  die("Error de conexión: " . mysqli_connect_error());
}

## 5.Ejecuta el instalador para crear las tablas de la base de datos
http://localhost/APP/install.php

## 6. Ejecutar la aplicación
http://localhost/APP/index.php
