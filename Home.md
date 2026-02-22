# Proyecto de Diseño de Software – Corte Uno

## 1. Presentación del Problema

La vida universitaria suele implicar la acumulación de trabajos y entregas en fechas cercanas, lo que dificulta una adecuada gestión del tiempo y puede afectar el rendimiento académico y el bienestar de los estudiantes. Este proyecto busca abordar esta problemática mediante una aplicación que simplifique la planificación y organización del tiempo destinado a tareas académicas, permitiendo distribuir de manera más eficiente las cargas de trabajo, así como incentivar una constancia en el seguimiento de estos horarios.

_**[Incrustar aquí el enlace al video o recurso creativo que explica el problema (puede ser una historia, sketch, animación, etc.).]**_

Con el fin de cumplir este objetivo, se han identificado y planteado los siguientes requerimientos funcionales:

---

## 2. Requerimientos Funcionales

### 2.1. Gestión de eventos y tareas

* La aplicación debe permitir agregar diferentes tipos de actividades (eventos, tareas, proyectos, entre otros), las cuales deben poder visualizarse de forma clara dentro de un calendario de forma diaria, semanal o mensual.
* La aplicación debe proporcionar un espacio para definir:

  * El tipo de actividad.
  * El tiempo estimado requerido para completarla.
  * El tiempo máximo que se dedicará de forma continua o el número de espacios máximos para su desarrollo.
  * El nivel de prioridad.
  * Una etiqueta que permita su clasificación.
* La aplicación debe permitir realizar ajustes manuales en la planificación de las actividades.

---

### 2.2. Planificación automática del tiempo

* La aplicación debe permitir definir horarios de disponibilidad para la realización de las actividades.
* La aplicación debe planificar automáticamente los espacios de trabajo dentro de los horarios definidos, teniendo en cuenta:

  * El tiempo máximo por sesión.
  * El número de sesiones definidas por el usuario.
* La aplicación debe permitir definir actividades fijas que no se modifiquen durante la planificación automática.
* La aplicación debe permitir configurar si dichas actividades fijas se repiten semanalmente y establecer una fecha límite para su repetición.
* La aplicación debe alertar al usuario cuando la configuración establecida sea incompatible con la correcta planificación de una actividad y sugerir ajustes necesarios para cumplir con su desarrollo.

---

### 2.3. Seguimiento y estadísticas

* La aplicación debe registrar la finalización de tareas con el fin de generar estadísticas que incentiven la disciplina del usuario.
* La aplicación debe permitir visualizar la constancia mediante:

  * La representación de tareas completadas y pendientes dentro del calendario (por ejemplo, mediante códigos de color).
  * Gráficos con el porcentaje de realización de actividades por día, semana y mes.
  * Una racha de días consecutivos en los que se hayan completado todas las tareas.
  * La evolución de una mascota virtual basada en un sistema de experiencia, obtenida por el uso del modo de enfoque y la finalización de tareas.

---

### 2.4. Modo de concentración y descansos

* La aplicación debe contar con un modo de concentración que permita configurar un cronómetro para marcar el tiempo de trabajo destinado a cada tarea.
* La aplicación debe permitir establecer intervalos de descanso asociados a las sesiones de concentración.

---

## 3. Fundamentos de Ingeniería de Software

**_Explica los atributos de calidad que tu sistema prioriza (por ejemplo: mantenibilidad, escalabilidad, seguridad)._**

El sistema prioriza diversos atributos de calidad con el fin de garantizar su correcto funcionamiento, facilidad de uso y capacidad de evolución a lo largo del tiempo. Entre los principales atributos considerados se encuentran:

---

### 3.1. Usabilidad

Dado que el propósito principal de la aplicación es simplificar la planificación y organización del tiempo académico, resulta fundamental que su uso sea intuitivo y fácil de comprender. Por esta razón, se prioriza que los usuarios puedan definir sus actividades, configurar su planificación y realizar ajustes sin enfrentar procesos complejos o confusos, facilitando así su adopción y uso constante en la vida universitaria.

---

### 3.2. Fiabilidad

La fiabilidad es un atributo clave, ya que cualquier falla en el funcionamiento del sistema podría generar desorganización en las actividades académicas y aumentar el estrés del usuario. En este sentido, se busca que la aplicación funcione de manera consistente y que la información registrada se mantenga íntegra, de modo que el estudiante pueda confiar en que su planificación se ejecutará según lo previsto.

---

### 3.3. Mantenibilidad

El sistema se diseña bajo principios de arquitectura modular con el objetivo de facilitar su mantenimiento y evolución a lo largo del tiempo. Esto permitirá realizar mejoras en el motor de planificación automática o incorporar nuevas funcionalidades, como elementos de seguimiento o gamificación, sin afectar el resto del sistema, asegurando así su adaptabilidad a nuevas necesidades o cambios futuros.

---

### 3.4. Rendimiento

Debido a que la aplicación incorpora un motor de planificación automática encargado de distribuir actividades en el tiempo disponible del usuario, el rendimiento se convierte en un factor crítico. Es necesario que el sistema procese esta información de forma eficiente y rápida para evitar interrupciones en la experiencia de uso y garantizar que la automatización represente una ayuda real en la gestión del tiempo.

---

### 3.5. Disponibilidad

La gestión de tareas académicas es especialmente importante en periodos de alta carga académica, como semanas de exámenes o entregas finales. Por ello, se prioriza que el usuario pueda acceder a su información en todo momento, incluso cuando no disponga de conexión a internet, permitiéndole consultar sus actividades y utilizar herramientas como el modo de concentración sin depender de la conectividad.

---

### 3.6. Portabilidad

Considerando que los estudiantes utilizan distintos dispositivos a lo largo de su rutina diaria, se prioriza que la aplicación sea accesible desde múltiples plataformas. Esto permitirá que el usuario pueda planificar sus actividades desde un computador o gestionar sus tiempos de trabajo y descanso desde un dispositivo móvil, garantizando así un acceso continuo y flexible a su planificación.

---

En conjunto, la priorización de atributos como la usabilidad, la fiabilidad, la mantenibilidad, el rendimiento, la disponibilidad y la portabilidad busca transformar la aplicación de una simple agenda en un asistente personal robusto. Al equilibrar una interfaz intuitiva con un motor de planificación eficiente y un sistema de gamificación en constante evolución, el proyecto no solo contribuye a resolver el problema logístico de las entregas académicas, sino que también ayuda a reducir la carga cognitiva y el estrés asociados a la vida universitaria.

---

## Diseño de Software

* _**Principios SOLID aplicados (mínimo 3)**_
* _**Patrones de diseño utilizados (mínimo 2)**_
* _**Justificación de cada elección**_
* _**Diagrama de clases UML (enlace o imagen)**_
* _**Diagramas de casos de uso o secuencia**_

## 4. Patrones de diseño utilizados

### 4.1. Singleton

El sistema incorpora un componente de gamificación representado mediante una mascota virtual, la cual debe mantenerse consistente y accesible desde distintos módulos de la aplicación, como el modo de concentración, el calendario o el sistema de estadísticas.

Con el fin de garantizar que la información asociada a la experiencia, nivel o progreso de dicha mascota se conserve de manera íntegra, se requiere que exista una única instancia encargada de gestionar su estado dentro de todo el sistema. En este sentido, la implementación del patrón Singleton permite centralizar esta responsabilidad en un único objeto administrador, evitando la creación de múltiples copias que puedan generar inconsistencias o conflictos en los datos compartidos entre módulos.

---

### 4.2. Strategy

Debido a la necesidad de adaptar el comportamiento del sistema a distintas preferencias de organización del tiempo y formas de visualización del progreso, se implementa el patrón Strategy con el fin de encapsular algoritmos que comparten un mismo propósito, pero difieren en su lógica interna.

Este patrón se utiliza en el motor de planificación automática para permitir la aplicación de distintos criterios de organización de las actividades académicas, tales como la priorización por urgencia, la distribución uniforme de la carga de trabajo o la adaptación a la disponibilidad del usuario. De esta manera, es posible modificar dinámicamente la lógica de planificación sin afectar los componentes responsables de ejecutar este proceso.

Asimismo, el patrón Strategy se emplea en la generación de histogramas de progreso, permitiendo calcular y representar diferentes métricas asociadas al desempeño diario del usuario, como el porcentaje de actividades completadas, la experiencia obtenida o la continuidad de la racha de cumplimiento.

De forma similar, este enfoque permite implementar diversas técnicas de gestión del tiempo dentro del modo de concentración, tales como Pomodoro, Deep Work o Tabata, las cuales comparten un mismo objetivo pero presentan variaciones en la distribución de los periodos de trabajo y descanso.

En conjunto, la utilización de este patrón favorece la extensibilidad del sistema, ya que posibilita la incorporación de nuevas estrategias de planificación, visualización o temporización sin requerir modificaciones en los módulos que dependen de estas funcionalidades.

---

### 4.3. Observer

Durante el uso de la aplicación, ciertas acciones realizadas por el usuario pueden generar múltiples efectos dentro del sistema. Por ejemplo, al marcar una tarea como completada, se requiere actualizar los indicadores visuales de progreso, incrementar la experiencia de la mascota virtual y verificar la continuidad de la racha de cumplimiento de actividades.

En este contexto, la implementación del patrón Observer permite que los distintos módulos interesados en estos cambios reaccionen de forma independiente ante la modificación del estado de una tarea. Así, el componente encargado de gestionar las tareas no necesita conocer directamente a los módulos de estadísticas o gamificación, sino que simplemente notifica el cambio ocurrido, permitiendo que los demás elementos suscritos respondan de manera desacoplada. Esto contribuye a mantener una arquitectura más modular y alineada con el principio de responsabilidad única.

---

### 4.4. Factory Method

La aplicación permite representar la información del calendario mediante diferentes estilos de visualización, tales como la vista diaria, semanal o mensual, así como distintos formatos de presentación, como el modo detallado o el modo de lista.

Con el fin de desacoplar el proceso de creación de estos componentes visuales de su utilización dentro del sistema, se implementa el patrón Factory Method. Este permite delegar la responsabilidad de instanciación a subclases especializadas encargadas de generar el tipo de vista requerido en cada contexto, facilitando así la incorporación de nuevos estilos de visualización sin modificar la lógica principal de la aplicación.

---

## 5. Aplicación de Principios SOLID en el Sistema

### 5.1. Principio de Responsabilidad Única (SRP)

Dentro del sistema, cada componente ha sido diseñado para cumplir con una única función claramente definida. Por ejemplo, la lógica encargada de gestionar la creación y el estado de las actividades académicas se encuentra separada de aquella que administra su planificación, seguimiento o representación gráfica. Esto permite que cambios en la forma en que se construyen o configuran dichas actividades no impacten directamente otros módulos relacionados con su ejecución o visualización.

De igual manera, la gestión del progreso asociado a los elementos de gamificación se concentra en un único componente responsable de mantener su estado, mientras que el cálculo de estadísticas o la actualización de indicadores visuales se delega a módulos independientes que reaccionan ante los cambios en el sistema. Esta separación de responsabilidades facilita el mantenimiento del código y reduce el acoplamiento entre los distintos componentes.

---

### 5.2. Principio de Abierto/Cerrado (OCP)

El sistema ha sido estructurado de manera que sus funcionalidades puedan ampliarse sin necesidad de modificar el comportamiento previamente implementado. En este sentido, es posible incorporar nuevos criterios de planificación automática, nuevas métricas de seguimiento o nuevas técnicas de gestión del tiempo sin alterar los módulos existentes que utilizan estas funcionalidades.

Esta característica resulta especialmente relevante en el motor de planificación automática, el generador de estadísticas y el modo de concentración, los cuales han sido diseñados para trabajar con diferentes estrategias intercambiables. De esta manera, el sistema puede adaptarse a nuevas metodologías de organización del tiempo o formas de visualización del progreso mediante la incorporación de nuevas implementaciones, manteniendo intacta la lógica principal que coordina su funcionamiento.

---

### 5.3. Principio de Inversión de Dependencias (DIP)

Los componentes principales del sistema dependen de abstracciones que definen comportamientos generales, en lugar de depender directamente de implementaciones específicas. Esto se evidencia en el funcionamiento del planificador de actividades, el generador de histogramas y el temporizador del modo de concentración, cuya lógica se apoya en contratos que representan distintas estrategias de organización, cálculo o temporización.

Como resultado, la incorporación de nuevas formas de planificación del tiempo, cálculo de métricas de progreso o gestión de intervalos de trabajo y descanso no requiere modificar el funcionamiento interno de estos componentes, sino únicamente proporcionar una nueva implementación que cumpla con el comportamiento esperado. Este enfoque favorece la flexibilidad del sistema y facilita su evolución ante nuevos requerimientos funcionales.

---

## Implementación

Describe cómo está estructurado el código. Incluye enlaces a las clases principales donde se aplican los patrones o principios.

![dyas-planificador-actividades-Diagrama de Clases drawio](https://github.com/user-attachments/assets/5e88b10c-d2d8-40f1-8063-4225906af1c1)

## Análisis Técnico
Explica cómo lograste cohesión, bajo acoplamiento y cumplimiento de los atributos de calidad.

## Créditos y Roles
Indica los integrantes del equipo y sus contribuciones principales.
