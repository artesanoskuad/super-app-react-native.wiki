# Splash Screen - Validaciones y Redirecciones

## 📌 Introducción
El Splash Screen es la primera pantalla que se muestra al iniciar la aplicación y su función principal es verificar ciertas condiciones antes de permitir el acceso del usuario. Esta pantalla incluye una animación Lottie con el logo del proyecto y un indicador de carga mientras se realizan las validaciones necesarias.

---

## 📌 Validaciones Realizadas en el Splash Screen
Durante la visualización de la animación de carga, la aplicación ejecuta las siguientes validaciones de manera secuencial:

### **1. Verificar si existe una actualización forzada**
- Se consulta al backend para obtener la versión mínima soportada.
- Se compara la versión instalada con la versión mínima requerida.
- **Si la versión instalada es menor a la requerida**, la aplicación redirige a la pantalla de actualización forzada.
- **Si la versión es válida**, la app continúa con la siguiente validación.

### **2. Validar autenticación del usuario**
- Se revisa si existe una sesión activa en la base de datos local (SQLite/Secure Storage).
- Si la sesión **ha expirado** (más de 30 días desde el último inicio de sesión), la aplicación redirige a la pantalla de inicio de sesión.
- Si la sesión es **válida**, la aplicación continúa con la siguiente validación.

### **3. Verificar seguridad del dispositivo**
- Se revisa si el dispositivo está alterado con permisos de root (Android) o jailbreak (iOS).
- Si el dispositivo **es inseguro**, se muestra una pantalla informando que la app no puede ejecutarse en dispositivos alterados.
- Si el dispositivo **es seguro**, la aplicación continúa con la siguiente validación.

### **4. Redirección a la pantalla correspondiente**
Una vez realizadas todas las validaciones, la aplicación decide a qué pantalla redirigir al usuario:
- **Si se requiere actualización forzada**, se muestra la pantalla de actualización obligatoria.
- **Si la sesión del usuario es inválida o ha expirado**, se redirige a la pantalla de autenticación.
- **Si el dispositivo es inseguro**, se muestra una pantalla informando la incompatibilidad del dispositivo con la aplicación.
- **Si todas las validaciones son exitosas**, se redirige al usuario a la pantalla de inicio (Home).

---

## 📌 Consideraciones Técnicas
- 📌 **El tiempo mínimo de visualización del Splash Screen es de 3 segundos** para asegurar una transición fluida.
- 📌 **Las validaciones se ejecutan en paralelo** para optimizar tiempos de carga.
- 📌 **Se usará Redux o Context API para manejar el estado de la autenticación y la versión de la app.**
- 📌 **Se implementará un sistema de logs** para registrar fallos en las validaciones.

---

## 📌 Pendientes
✅ Implementar la animación Lottie en React Native.
✅ Definir los endpoints de backend para obtener la versión mínima y validar la autenticación.
✅ Configurar Redux para manejar el estado global de autenticación y seguridad.
✅ Agregar pruebas unitarias para cada validación realizada en el Splash Screen.
✅ Definir los estilos de la pantalla Splash según las guidelines de Android e iOS.
