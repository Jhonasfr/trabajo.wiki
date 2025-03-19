Una API REST desarrollada con *Flask* y *SQLite* para gestionar estudiantes, permitiendo operaciones *CRUD* (Crear, Leer, Actualizar y Eliminar).  

Características  

✔ *Interfaz sencilla:* Servir el frontend (index.html)
✔ *Base de datos SQLite:* Almacena estudiantes nombre y edad.  
✔ *API REST:* Soporta GET, POST, PUT y DELETE para la gestión de estudiantes.  

## ⚙ Requisitos Previos  

🔹 *Python 3.x* instalado en tu sistema.  
🔹 *Flask* y otras dependencias (se instalan con pip).  

---

## 🛠 Instalación y Ejecución  

### 1️⃣ Clonar el repositorio  

git clone https://github.com/Jhonasfr/jhdd.py.git
cd tu-repo

2️⃣ Instalar dependencias
Copiar
Editar
pip install -r requirements.txt

3️⃣ Ejecutar la API

Copiar
Editar
python app.py

4️⃣ Acceder a la API
🔹 Desde tu navegador o Postman:


Copiar
Editar
http://localhost:5000/estudiantes
🔹 Para acceder desde otra computadora en la misma red:

Copiar
Editar
http://TU-IP-LOCAL:5000/estudiantes