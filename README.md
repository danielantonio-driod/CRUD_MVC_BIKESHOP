# BikeShop CRUD Django

## Requisitos
- Python 3.8+
- MySQL
- pip

## Instalación

1. Clona el repositorio o descarga el código.
2. Crea y activa un entorno virtual:
   ```powershell
   python -m venv myenv
   .\myenv\Scripts\Activate
   ```
3. Instala las dependencias:
   ```powershell
   pip install -r requirements.txt
   ```
4. Crea la base de datos en MySQL:
   ```sql
   CREATE DATABASE mi_proyecto CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
5. Configura los datos de acceso a la base de datos en `mi_proyecto/settings.py`.
6. Aplica las migraciones:
   ```powershell
   python manage.py migrate
   ```
7. Crea un superusuario:
   ```powershell
   python manage.py createsuperuser
   ```
8. Ejecuta el servidor:
   ```powershell
   python manage.py runserver
   ```

## Uso
- Accede a `http://127.0.0.1:8000/` para la página de inicio.
- Accede a `/admin/` para el panel de administración.
- CRUD de productos disponible en `/productos/` (requiere login).

## Notas
- El sistema requiere autenticación para gestionar productos.
- Bootstrap 5 incluido vía CDN para una interfaz moderna.
