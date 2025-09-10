# Reglas de Programación para CABA-Pro

## Directrices Generales
- Seguir la Guía de Estilo de Google para Java en la formateación y documentación del código.
- Usar comentarios Javadoc para todas las clases, métodos y campos.
- Asegurar nombres significativos y descriptivos para variables, métodos y clases.
- Evitar importaciones no utilizadas y código redundante.

## Estructura del Proyecto
- Organizar el código en paquetes según su funcionalidad:
  - `controller/`: Controladores web.
  - `dto/`: Objetos de Transferencia de Datos (DTO).
  - `model/`: Entidades JPA.
  - `repository/`: Interfaces de acceso a datos.
  - `service/`: Lógica de negocio.
- Usar plantillas Thymeleaf para las vistas y colocarlas en el directorio `templates/`.
- Almacenar recursos estáticos (CSS, JS) en el directorio `static/`.

## Diseño de Entidades
- Anotar las clases de entidad con `@Entity`.
- Usar `@Id` y `@GeneratedValue` para las claves primarias.
- Definir relaciones usando `@OneToMany`, `@ManyToOne`, etc., con las anotaciones `@JoinColumn` correspondientes.
- Usar `@Enumerated(EnumType.STRING)` para campos de tipo enumerado.

## Diseño de Enumeraciones
- Documentar cada enumeración y sus constantes con Javadoc.
- Usar enumeraciones para conjuntos fijos de constantes, como roles, estados y categorías.

## Diseño de Métodos
- Mantener los métodos enfocados en una sola responsabilidad.
- Usar nombres de parámetros significativos y documentar su propósito.
- Evitar valores codificados; usar constantes o archivos de configuración.

## Manejo de Excepciones
- Manejar las excepciones de manera adecuada y proporcionar mensajes de error significativos.
- Usar `@ControllerAdvice` de Spring para el manejo global de excepciones.

## Configuración de la Base de Datos
- Usar H2 Database para desarrollo y pruebas.
- Configurar las propiedades de la base de datos en `application.properties` o `application-dev.properties`.
- Habilitar la consola de H2 para depuración.

## Seguridad
- Implementar control de acceso basado en roles (RBAC) para la autenticación y autorización de usuarios.
- Usar Spring Security para gestionar el inicio de sesión y el registro.

## Pruebas
- Escribir pruebas unitarias para servicios y controladores.
- Usar nombres de prueba significativos para describir el escenario que se está probando.
- Simular dependencias para aislar la unidad bajo prueba.

## Control de Versiones
- Realizar commits con mensajes descriptivos.
- Seguir una estrategia de ramas consistente (por ejemplo, ramas de características, ramas de corrección urgente).

## Documentación
- Mantener actualizado el archivo `README.md` con detalles del proyecto, pasos de instalación e instrucciones de uso.
- Documentar las reglas y directrices de codificación en un archivo `CodingRules.md`.

---

Este documento sirve como referencia para mantener la calidad y consistencia del código en el proyecto CABA-Pro.