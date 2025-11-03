# 🎌 Recomendador de Animes

Sistema de recomendación de animes basado en valoraciones de usuario, desarrollado con **Flask (BackEnd)** y una interfaz web HTML + CSS con temática anime futurista 🌌.

---

## 🚀 Iniciar el BackEnd

1. Abre una terminal dentro de la carpeta del proyecto (por ejemplo, `/back`).
2. Instala las dependencias necesarias:
   ```bash
   pip install -r requirements.txt
   ```
3. Ejecuta el servidor:
   ```bash
   python app.py
   ```
4. Por defecto, el servidor se ejecutará en:
   ```
   http://127.0.0.1:5000
   ```

---

## 💻 Iniciar el FrontEnd

1. Abre el archivo `logginweb.html` en tu navegador (usa doble clic o “Abrir con > navegador”).
2. Inicia sesión con un usuario válido.
3. Una vez logueado, accederás automáticamente al panel principal (`app.html`).

---

## 🧠 Cómo usar la aplicación

1. Inicia sesión con tu usuario.
2. En la interfaz principal podrás:
   - Entrenar el modelo de recomendaciones.
   - Verificar el estado del sistema.
   - Obtener recomendaciones personalizadas.
3. En la sección de resultados, se mostrarán los animes más afines según tus puntuaciones previas.

---

## 🧩 Estructura del proyecto

```
📂 Proyecto_Recomendador_Animes
 ┣ 📂 back
 ┃ ┣ 📜 app.py
 ┃ ┣ 📂 models
 ┃ ┃ ┣ 📜 recommendation_model.py
 ┣ 📂 data
 ┃ ┃ ┣ 📜 anime.csv
 ┃ ┃ ┣ 📜 rating.csv
 ┃ ┃ ┣ 📜 users.json
 ┣ 📂 front
 ┃ ┣ 📜 logginweb.html
 ┃ ┣ 📜 app.html
 ┃ ┣ 📜 style.css
```

---

## 🧠 Machine Learning

El modelo implementa un **sistema de recomendación colaborativo**, que analiza las valoraciones de los usuarios para detectar patrones y sugerir animes con características similares a los que más les gustan.

### 📊 Características técnicas:
- **Python + Flask** para el servidor BackEnd  
- **pandas + numpy** para manejo de datos  
- **Modelo colaborativo simple basado en similitud de usuarios**  
- **Estructura modular (modelo separado del servidor)**  

---

## 🎨 Diseño del FrontEnd

- Interfaz visual tipo **anime / cyberpunk** con degradados morado-azules  
- Fondos personalizables con imágenes de anime  
- Botones animados con efectos “glow” y hover  
- Distribución responsive (se adapta a pantallas pequeñas)  
- Integración con el sistema de recomendaciones del BackEnd  

---

## 📸 Vista previa

### 🔑 Pantalla de Inicio de Sesión
![Login Preview](https://i.imgur.com/7fQmsfG.png)

### 🎌 Panel Principal del Recomendador
![App Preview](https://i.imgur.com/dpzL17O.png)

---

## ⚙️ Tecnologías utilizadas

### 🔹 BackEnd
- Flask
- pandas / numpy
- joblib (para guardar modelos)
- Flask-CORS

### 🔹 FrontEnd
- HTML5 + CSS3
- JavaScript (fetch API)
- Animaciones CSS tipo “neón anime”

---

## 🧾 Autores

**Pablo y Mario**  
- 💻 Proyecto de recomendador de animes — 2025  
- 📚 Desarrollado como práctica de integración Flask + FrontEnd
- 📜 Todos los Derechos Reservados

---

