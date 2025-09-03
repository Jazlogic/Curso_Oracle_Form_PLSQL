# Módulo 4: PL/SQL Avanzado - Nivel Mid-Level

## 📚 Descripción
Este módulo profundiza en conceptos avanzados de PL/SQL, incluyendo cursores explícitos, manejo avanzado de excepciones, paquetes, tipos de datos compuestos, triggers avanzados, y optimización básica. Desarrollarás habilidades para crear aplicaciones PL/SQL robustas y eficientes.

## 🎯 Objetivos del Módulo
- Dominar cursores explícitos y REF CURSORS
- Implementar manejo avanzado de excepciones
- Crear y usar paquetes (Packages)
- Trabajar con tipos de datos compuestos (Records, Collections)
- Desarrollar triggers avanzados
- Implementar transacciones y control de concurrencia
- Aplicar técnicas básicas de optimización
- Crear aplicaciones PL/SQL escalables

## 📋 Prerrequisitos
- Completar Módulo 1: Fundamentos de Oracle y PL/SQL
- Completar Módulo 2: Estructuras de Control y Funciones
- Completar Módulo 3: Oracle Forms Básico
- Conocimiento sólido de PL/SQL básico
- Experiencia con funciones y procedimientos

## 🛠️ Tecnologías y Herramientas
- **PL/SQL**: Lenguaje de programación avanzado
- **Oracle Database 21c XE**: Base de datos
- **Oracle SQL Developer**: Herramienta de desarrollo
- **SQL*Plus**: Interfaz de línea de comandos

## 📖 Estructura del Módulo

### 📚 Clases Disponibles

| Clase | Título | Descripción | Duración Estimada |
|-------|--------|-------------|-------------------|
| [Clase 1](clase_1_cursores_explicitos.md) | Cursores Explícitos | DECLARE, OPEN, FETCH, CLOSE, %ROWTYPE | 4-5 horas |
| [Clase 2](clase_2_ref_cursors.md) | REF CURSORS | Cursor variables, SYS_REFCURSOR, parámetros | 3-4 horas |
| [Clase 3](clase_3_manejo_excepciones_avanzado.md) | Manejo Avanzado de Excepciones | Excepciones personalizadas, RAISE_APPLICATION_ERROR | 3-4 horas |
| [Clase 4](clase_4_paquetes_basicos.md) | Paquetes Básicos | Package specification, body, variables globales | 4-5 horas |
| [Clase 5](clase_5_paquetes_avanzados.md) | Paquetes Avanzados | Overloading, forward declarations, initialization | 3-4 horas |
| [Clase 6](clase_6_records_collections.md) | Records y Collections | %ROWTYPE, TYPE, VARRAY, Nested Table | 4-5 horas |
| [Clase 7](clase_7_triggers_avanzados.md) | Triggers Avanzados | BEFORE/AFTER, INSTEAD OF, Compound triggers | 4-5 horas |
| [Clase 8](clase_8_transacciones_concurrencia.md) | Transacciones y Concurrencia | COMMIT, ROLLBACK, LOCK, Isolation levels | 3-4 horas |
| [Clase 9](clase_9_optimizacion_basica.md) | Optimización Básica | Bulk operations, FORALL, BULK COLLECT | 3-4 horas |
| [Clase 10](clase_10_proyecto_inventario.md) | Proyecto: Sistema de Inventario | Sistema completo con todas las técnicas avanzadas | 5-6 horas |

## 🚀 Navegación Rápida

### **Empezar Aquí** → [Clase 1: Cursores Explícitos](clase_1_cursores_explicitos.md)

### **Continuar con** → [Clase 2: REF CURSORS](clase_2_ref_cursors.md)

### **Manejo de Errores** → [Clase 3: Manejo Avanzado de Excepciones](clase_3_manejo_excepciones_avanzado.md)

### **Paquetes** → [Clase 4: Paquetes Básicos](clase_4_paquetes_basicos.md) → [Clase 5: Paquetes Avanzados](clase_5_paquetes_avanzados.md)

### **Tipos de Datos** → [Clase 6: Records y Collections](clase_6_records_collections.md)

### **Triggers y Transacciones** → [Clase 7: Triggers Avanzados](clase_7_triggers_avanzados.md) → [Clase 8: Transacciones y Concurrencia](clase_8_transacciones_concurrencia.md)

### **Optimización** → [Clase 9: Optimización Básica](clase_9_optimizacion_basica.md)

### **Proyecto Final** → [Clase 10: Proyecto: Sistema de Inventario](clase_10_proyecto_inventario.md)

## 📋 Contenido Detallado

### **Clase 1: Cursores Explícitos**
- Concepto de cursores explícitos
- Sintaxis: DECLARE, OPEN, FETCH, CLOSE
- %ROWTYPE y %TYPE
- Cursor FOR loops
- Cursores con parámetros
- Mejores prácticas

### **Clase 2: REF CURSORS**
- Cursor variables
- SYS_REFCURSOR
- REF CURSORS como parámetros
- Weak vs Strong REF CURSORS
- Uso en procedimientos y funciones
- Ejemplos prácticos

### **Clase 3: Manejo Avanzado de Excepciones**
- Excepciones personalizadas
- RAISE_APPLICATION_ERROR
- Propagación de excepciones
- Manejo de excepciones en paquetes
- Logging de errores
- Mejores prácticas

### **Clase 4: Paquetes Básicos**
- Concepto de paquetes
- Package specification vs body
- Variables globales en paquetes
- Procedimientos y funciones en paquetes
- Inicialización de paquetes
- Scope de elementos

### **Clase 5: Paquetes Avanzados**
- Overloading de procedimientos y funciones
- Forward declarations
- Paquetes de utilidades
- Paquetes de constantes
- Paquetes de tipos
- Mejores prácticas de diseño

### **Clase 6: Records y Collections**
- %ROWTYPE records
- TYPE records personalizados
- VARRAY (Variable Arrays)
- Nested Tables
- Associative Arrays (INDEX BY)
- Operaciones con collections

### **Clase 7: Triggers Avanzados**
- Triggers BEFORE/AFTER
- INSTEAD OF triggers
- Compound triggers
- Triggers de sistema
- Triggers de DDL
- Mejores prácticas

### **Clase 8: Transacciones y Concurrencia**
- Concepto de transacciones
- COMMIT y ROLLBACK
- SAVEPOINT
- Locks y deadlocks
- Isolation levels
- Control de concurrencia

### **Clase 9: Optimización Básica**
- Bulk operations
- FORALL statement
- BULK COLLECT
- Optimización de cursores
- Mejores prácticas de performance
- Profiling básico

### **Clase 10: Proyecto: Sistema de Inventario**
- Diseño del sistema de inventario
- Implementación con paquetes
- Manejo de transacciones
- Triggers de auditoría
- Optimización de consultas
- Testing y debugging

## 🎯 Resultados del Aprendizaje

Al completar este módulo, serás capaz de:

✅ **Implementar cursores explícitos eficientemente**
✅ **Usar REF CURSORS para flexibilidad**
✅ **Manejar excepciones de forma robusta**
✅ **Crear y usar paquetes complejos**
✅ **Trabajar con tipos de datos compuestos**
✅ **Desarrollar triggers avanzados**
✅ **Implementar transacciones seguras**
✅ **Optimizar código PL/SQL**

## 🛠️ Herramientas y Recursos

### **Entorno de Desarrollo**
- Oracle SQL Developer
- SQL*Plus
- Oracle Database 21c XE

### **Recursos de Aprendizaje**
- [PL/SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/)
- [PL/SQL User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/)

## 📝 Evaluación y Práctica

### **Ejercicios por Clase**
Cada clase incluye ejercicios prácticos:
- Implementación de cursores
- Creación de paquetes
- Manejo de excepciones
- Optimización de código

### **Proyecto Final del Módulo**
**Sistema de Inventario Avanzado** - Un sistema completo que incluye:
- Gestión de productos y categorías
- Control de stock y movimientos
- Paquetes de utilidades
- Triggers de auditoría
- Optimización de performance

## 🚀 Próximos Pasos

Después de completar este módulo, estarás listo para continuar con:

- **Módulo 5**: Oracle Forms Intermedio
- **Módulo 6**: Integración de Datos

## 💡 Consejos para el Éxito

1. **Practica con casos reales**: Usa ejemplos de negocio reales
2. **Optimiza tu código**: Siempre busca la eficiencia
3. **Maneja errores robustamente**: Implementa manejo de excepciones completo
4. **Usa paquetes apropiadamente**: Organiza tu código en paquetes lógicos
5. **Documenta tu código**: Comenta funciones y procedimientos complejos
6. **Prueba exhaustivamente**: Verifica todos los casos edge

## 🔗 Enlaces Útiles

- **[Módulo 3: Oracle Forms Básico](../junior_3/README.md)** - Módulo anterior
- **[Módulo 5: Oracle Forms Intermedio](../midLevel_2/README.md)** - Siguiente módulo
- **[📚 Índice Completo](../INDICE_COMPLETO.md)** - Vista detallada de todos los módulos

---

## 🎉 ¡Domina PL/SQL Avanzado!

**Primera clase**: [Clase 1: Cursores Explícitos](clase_1_cursores_explicitos.md)

**Duración total del módulo**: 35-45 horas

**Nivel de dificultad**: Intermedio

**Requisitos previos**: Módulos 1, 2 y 3 completados

---

*¡Desarrolla aplicaciones PL/SQL profesionales y escalables! 🚀*
