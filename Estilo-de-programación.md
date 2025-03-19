# Guía de Estilo de Programación

Para garantizar un código limpio, mantenible y alineado con buenas prácticas, en nuestro proyecto utilizamos **SonarQube for IDE** como herramienta de análisis estático de código.

## ¿Qué es SonarQube?

SonarQube es una plataforma de inspección continua de código que permite detectar errores, vulnerabilidades y malas prácticas en el desarrollo de software. Su integración con el IDE ayuda a mantener la calidad del código en tiempo real, asegurando que se cumplan estándares de seguridad, mantenibilidad y eficiencia.

## Reglas y Estándares Implementados

El análisis de SonarQube se basa en un conjunto de reglas predefinidas y personalizadas, incluyendo:

* Convenciones de codificación: Uso correcto de nombres de variables, clases y métodos siguiendo la nomenclatura estándar de Java.
* Estructura y organización: Buenas prácticas en la organización de paquetes, clases y métodos para mejorar la legibilidad y modularidad.
* Calidad del código: Detección de código duplicado y violaciones a principios SOLID.
* Seguridad: Identificación de vulnerabilidades y riesgos potenciales en el código.
* Gestión de dependencias: Revisión de bibliotecas y versiones para evitar el uso de código obsoleto o inseguro.

## Integración con el IDE

Para garantizar la aplicación de estas reglas en el desarrollo diario, hemos integrado SonarQube como una extensión en VSCode. Esto permite a los desarrolladores recibir alertas en tiempo real directamente en el editor, facilitando la detección y corrección de problemas antes de realizar un commit.

Con esta configuración, aseguramos que el código cumpla con los estándares de calidad desde las primeras etapas del desarrollo, mejorando la seguridad y mantenibilidad del proyecto.
