# Bienvenido a la Wiki del Proyecto

## Introducción

Esta wiki contiene la documentación del proyecto, incluyendo historias de usuario, requisitos funcionales y guías técnicas para el desarrollo del software.

## Estructura de la Wiki

A continuación, se presentan las diferentes secciones que conforman la documentación del proyecto:

- **[Autenticación de Usuario](#autenticacion-de-usuario)**
- Otras secciones que se agregarán conforme avance el desarrollo.

## Autenticación de Usuario

[Consulta la historia de usuario para la autenticación de usuario](#autenticacion-de-usuario).

---

# Autenticación de Usuario

## Historia de Usuario

**Como** usuario, **quiero** iniciar sesión en la aplicación usando mi nombre de usuario, contraseña o biometría, **para** acceder a mis datos personales de manera segura y rápida.

## Historias Técnicas

1. **Configuración de la Lista de Usuarios Local**

   - Crear una lista predefinida de usuarios y almacenarla de forma segura en la aplicación.
   - Implementar la lógica para validar las credenciales del usuario contra esta lista.

2. **Implementación de Autenticación con Biometría**

   - Integrar la opción de autenticación biométrica (huella digital, reconocimiento facial) si el dispositivo lo soporta.
   - Ofrecer alternativas como PIN o patrón en caso de que el usuario prefiera no usar biometría.

3. **Almacenamiento Seguro de Credenciales**

   - Implementar un método seguro para almacenar las credenciales localmente.
   - Usar cifrado para proteger los datos sensibles.

4. **Manejo de Sesiones Locales**

   - Desarrollar un sistema para gestionar sesiones de usuario localmente.
   - Asegurar que las sesiones se puedan cerrar de forma segura y que expiren correctamente.

5. **Configuración de Opciones de Biometría**

   - Detectar si la biometría no está configurada durante la primera autenticación.
   - Ofrecer al usuario la posibilidad de configurar PIN, patrón, huella digital o reconocimiento facial.
   - Permitir al usuario elegir no usar biometría.

---

Pronto se agregarán más funcionalidades a esta wiki. Mantente atento a las actualizaciones.
