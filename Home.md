# Exámenes de Sangre: Arquitectura Hexagonal + patrones GoF

Refactorización del proyecto [WolframDev/ParadigmasExamen2](https://github.com/WolframDev/ParadigmasExamen2) hacia **Arquitectura Hexagonal (Ports & Adapters)** con los patrones **Builder** (creacional), **Facade** (estructural) y **Observer** (comportamiento).

Código e instrucciones de instalación: [README del repositorio](https://github.com/BryanL22/ParadigmasExamen2#readme).

## Entregables

| Actividad | Entregable | Archivo |
|---|---|---|
| 1. Análisis del proyecto original | Diagnóstico y diagrama de arquitectura actual | [actividad1.pdf](archivos/actividad1.pdf) |
| 2. Refactorización a Arquitectura Hexagonal | Diagrama de dominio | [dominio2.png](archivos/dominio2.png) |
| 2. Refactorización a Arquitectura Hexagonal | Diagrama de arquitectura | [arquitectura2.png](archivos/arquitectura2.png) |
| 3. Patrones GoF | Diagrama de clases con patrones | [dominio3.png](archivos/dominio3.png) |
| 3. Patrones GoF | Informe de patrones | [actividad3.pdf](archivos/actividad3.pdf) |
| 4. Pruebas y documentación | Resumen del análisis con SonarQube | [sonarqube.png](archivos/sonarqube.png) |
| 5. Video de sustentación | video5 | [video5.mp4](https://github.com/BryanL22/ParadigmasExamen2/releases/download/video5/video5.mp4) |

## 1. Arquitectura original

![Arquitectura original](archivos/arquitectura1.png)

## 2. Arquitectura Hexagonal

### Modelo de dominio (dominio2)
![dominio2](archivos/dominio2.png)

### Arquitectura de la solución (arquitectura2)
![arquitectura2](archivos/arquitectura2.png)

## 3. Patrones GoF (dominio3)

| Patrón | Categoría | Clases |
|---|---|---|
| Builder | Creacional | `ExamenSangre`, `ExamenSangre.Builder` |
| Facade | Estructural | `GestionExamenesFacade` |
| Observer | Comportamiento | `PublicadorEventos`, `ObservadorExamen`, `ObservadorBitacora`, `PrimaryController` |

![dominio3](archivos/dominio3.png)

## 4. Pruebas y SonarQube

17 pruebas unitarias JUnit 5 (`mvn clean verify`). Cobertura de 96,1 % en SonarQube; el adaptador JavaFX queda excluido porque necesita la interfaz gráfica para probarse.

Análisis con SonarQube 9.9 LTS Community: **Quality Gate aprobado**, con 0 bugs, 0 vulnerabilidades, 0 security hotspots, 0 code smells, 96,1 % de cobertura, calificación **A** en confiabilidad, seguridad y mantenibilidad, y 0 % de duplicación.

![Resumen SonarQube](archivos/sonarqube.png)

## 5. Video de sustentación

https://github.com/BryanL22/ParadigmasExamen2/releases/download/video5/video5.mp4
