# 📋 Rúbrica de Evaluación - Semana 13

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Componentes UI, Animaciones y Theming

---

## 📊 Distribución de Calificación

| Tipo de Evidencia | Porcentaje | Puntos      |
| ----------------- | ---------- | ----------- |
| 📦 Proyecto       | 100%       | 100 pts     |
| **Total**         | **100%**   | **100 pts** |

---

## 📚 Recursos de Aprendizaje (No Evaluados)

La teoría y los ejercicios son **recursos de preparación** para el proyecto. No son entregables evaluados, pero se recomienda completarlos para dominar los conceptos necesarios:

- **Teoría**: Headless components, Framer Motion, Theming, Design Systems
- **Ejercicio 1**: Modal con Radix Dialog (práctica de accesibilidad)
- **Ejercicio 2**: Animaciones con Framer Motion (práctica de animaciones)
- **Ejercicio 3**: Theme Switcher (práctica de theming)
- **Ejercicio 4**: Design Tokens (práctica de tokens)

---

## 📦 Proyecto: Mini Design System (100 pts)

### Funcionalidad (40 pts)

| Componente   | Puntos | Criterio                                                |
| ------------ | ------ | ------------------------------------------------------- |
| Button       | 8      | Variantes (primary, secondary, ghost), tamaños, estados |
| Card         | 8      | Composable (Header, Body, Footer), variantes            |
| Dialog/Modal | 8      | Accesible, animado, composable                          |
| Input        | 8      | Estados (error, disabled), labels, helper text          |
| Badge/Tag    | 8      | Variantes de color y tamaño                             |

### Adaptación al Dominio (35 pts)

| Funcionalidad   | Puntos | Criterio                                      |
| --------------- | ------ | --------------------------------------------- |
| Componentes     | 15     | Nombres y props adaptados al dominio asignado |
| Dark/Light Mode | 10     | Toggle funcional con transición suave         |
| Animaciones     | 10     | Consistentes en hover, focus, mount           |

### Calidad del Código (25 pts)

| Aspecto       | Puntos | Criterio                                    |
| ------------- | ------ | ------------------------------------------- |
| TypeScript    | 8      | Todos los componentes correctamente tipados |
| Design Tokens | 7      | Sistema coherente de colores y espaciado    |
| Accesibilidad | 5      | Navegación por teclado, ARIA labels         |
| Documentación | 5      | README con uso de cada componente           |

---

## ✅ Checklist de Entrega

### Preparación (No evaluada)

- [ ] Teoría revisada
- [ ] Ejercicio 1: Modal con Radix accesible
- [ ] Ejercicio 2: Animaciones con variants
- [ ] Ejercicio 3: Theme switcher persistente
- [ ] Ejercicio 4: Tokens implementados

### Proyecto (Evaluado - 100%)

- [ ] Mínimo 5 componentes del sistema
- [ ] Componentes adaptados al dominio asignado
- [ ] Soporte dark/light mode
- [ ] Animaciones con Framer Motion
- [ ] Props tipados con TypeScript
- [ ] Accesibilidad básica (a11y)
- [ ] Nomenclatura en inglés
- [ ] Comentarios en español
- [ ] Sin errores de TypeScript
- [ ] README con documentación

---

## 🎯 Criterios de Aprobación

**Mínimo para aprobar: 70 puntos (70%)**

| Nivel            | Puntaje | Descripción                                                  |
| ---------------- | ------- | ------------------------------------------------------------ |
| 🏆 Excelente     | 90-100  | Domina headless UI, animaciones avanzadas y theming completo |
| ✅ Satisfactorio | 70-89   | Implementa componentes funcionales con theming básico        |
| ⚠️ En desarrollo | 50-69   | Componentes básicos, falta integración completa              |
| ❌ Insuficiente  | <50     | No logra implementar sistema coherente                       |

> **⚠️ Importante:** Se requiere un mínimo de 70% en el proyecto para aprobar la semana.

---

## 📝 Criterios Específicos por Dominio

El proyecto debe adaptarse al dominio asignado:

| Dominio        | Adaptación de Componentes                     |
| -------------- | --------------------------------------------- |
| 📖 Biblioteca  | BookCard, LoanDialog, StatusBadge             |
| 💊 Farmacia    | MedicineCard, PrescriptionModal, StockBadge   |
| 🏋️ Gimnasio    | MemberCard, ClassDialog, StatusBadge          |
| 🍽️ Restaurante | DishCard, OrderModal, CategoryBadge           |
| 🏥 Hospital    | PatientCard, AppointmentDialog, PriorityBadge |

---

## 🔗 Referencias

- [📚 Contenido Teórico](1-teoria/)
- [💻 Ejercicios](2-ejercicios/)
- [🎯 Proyecto](3-proyecto/)
- [📖 Glosario](5-glosario/)

---

_Rúbrica Semana 13 · Etapa 4: Styling y UI (2/2) · Febrero 2026_
