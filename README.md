# MultiMáquina — Industrial Engineering and Aggregate Optimization

A modular industrial software platform for particle-size distribution analysis, constrained aggregate blending and engineering decision support.

## Engineering problem

Given measured sieve curves for available materials, determine blend proportions that approach a target grading curve while respecting physical constraints and specification bands. When available materials cannot satisfy the target, diagnose the residual and propose corrective aggregate profiles for engineering evaluation.

## Numerical methods

For material curves $P_i(s)$ and mass fractions $w_i$, the blended passing curve is $P(s)=\\sum_i w_i P_i(s)$, with $w_i\\geq0$ and $\\sum_i w_i=1$.

The documented optimization engine uses SciPy SLSQP to minimize deviation from the target under constraints. Logarithmic interpolation aligns curves on a common sieve grid. Solver convergence does not by itself establish global optimality or physical feasibility of a proposed corrective material.

## Workflow

```mermaid
flowchart TD
    A[Measured sieve curves] --> B[Normalize and align curves]
    B --> C[Constrained blend optimization]
    C --> D[Evaluate specification bands]
    D --> E[Residual diagnosis by sieve and zone]
    E --> F[Corrective aggregate proposal]
    F --> G[Reoptimization and validation]
    G --> H[Charts and engineering reports]
```

- Passing, cumulative retained and individual retained percentage conversions.
- Coarse, medium and fine fraction analysis.
- Residual diagnosis explaining where available materials fall short.
- Virtual corrective aggregate profiles and iterative reoptimization.
- Comparative charts, technical reports and multiuser access.

## Architecture and stack

| Layer | Technologies |
| --- | --- |
| Numerical computing | Python, NumPy, SciPy, pandas |
| Web application | Flask, Blueprints, Jinja2, JavaScript |
| Persistence | SQLAlchemy, relational database drivers |
| Reporting | Matplotlib, ReportLab, openpyxl |
| Industrial connectivity | VPN-based remote integration, Modbus TCP, SNMP |
| Deployment | Docker, Docker Compose, AWS EC2, CI workflows |

The repository separates controllers, models, utilities, templates and static assets. ## Industrial connectivity and remote integration

The platform uses a microservices-based architecture for remote industrial integration via VPN, including sensors, PLCs and inverters. Device communication and diagnostics include Modbus TCP and SNMP, with inverter-specific integration modules and diagnostic scripts. This architecture enables remote access to industrial equipment without requiring direct public exposure of device interfaces.

Microservice topology, VPN deployment and live PLC/sensor connectivity are described as part of the system architecture; they have not been independently tested in this documentation update.

## Infrastructure and security

Industrial microservices communicate with remote equipment through VPN connectivity. The containerized application architecture separates industrial communication from web-facing workflows. Authentication and user sessions protect application access; private network routing limits direct exposure of industrial device interfaces. Nginx and HTTPS/TLS are part of the deployment architecture as described by the project owner; the live configuration has not been independently audited. Internal network addresses and credentials are intentionally omitted.

## Repository structure

- `src/controller/`: application and engineering logic.
- `src/model/`: persistence models.
- `src/utils/`: shared utilities.
- `src/templates/`, `src/static/`: web interface.
- `tests/` and root test scripts: numerical and integration checks.
- `Dockerfile`, `docker-compose.yml`, `.github/`: deployment and automation assets.

## Technical references

- [Data normalization](IMPLEMENTACION_NORMALIZACION_DATOS.md)
- [Residual diagnosis](FASE3_DIAGNOSTICO_RESIDUAL.md)
- [Corrective aggregate proposals](IMPLEMENTACION_PROPUESTA_AGREGADOS.md)
- [Integration report](TEST_REAL_INTEGRACION_REPORTE.md)

## Validation and limitations

The repository includes test cases and documented integration results. This README refresh does not independently reproduce those results or verify the live deployment. Proposed virtual aggregates require physical material availability and engineering validation before production use.

---

## Original technical documentation (Spanish)

# multiMaquinaGervasi
Estimado,

Se presenta a continuación la documentación técnica formal del sistema de optimización granulométrica desarrollado, incluyendo su arquitectura matemática, estructural y de despliegue en infraestructura cloud.

---

1. OBJETIVO DEL SISTEMA

Desarrollar una plataforma digital capaz de:

* Analizar curvas granulométricas reales.
* Compararlas con curvas objetivo normativas.
* Minimizar automáticamente la desviación global.
* Corregir variaciones locales entre tamices.
* Generar recomendaciones técnicas e informes automáticos.
* Permitir acceso remoto y gestión multiusuario.

---

2. FORMULACIÓN MATEMÁTICA

El sistema resuelve el siguiente problema de optimización con restricciones:

Minimizar:

```
min_w  error(mezcla, curva_objetivo)
```

Sujeto a:

```
Σ w_i = 1  
0 ≤ w_i ≤ 1  
```

Donde:

* w_i son las proporciones de cada material.
* La mezcla es la combinación lineal de curvas individuales.
* La función error corresponde al error cuadrático medio respecto a la curva objetivo.

Este problema no tiene solución analítica cerrada y requiere optimización numérica formal.

---

3. MOTOR DE OPTIMIZACIÓN

Se implementa el algoritmo SLSQP (Sequential Least Squares Programming):

* Optimización multivariable con restricciones.
* Garantiza cumplimiento físico (100% total).
* Impide valores negativos o superiores al límite.
* Converge al mínimo error posible respetando las condiciones físicas.

El sistema:

* Parte de una combinación inicial.
* Evalúa el error respecto a la curva ideal.
* Ajusta iterativamente las proporciones.
* Minimiza desviaciones globales y locales entre tamices consecutivos.

---

4. CORRECCIÓN DE VARIACIONES GRANULOMÉTRICAS

Además de minimizar el error global, el sistema:

* Detecta desviaciones individuales por tamiz.
* Identifica excesos o déficits.
* Reduce discontinuidades entre tamaños consecutivos.
* Analiza zonas granulométricas (gruesos, medios y finos).
* Genera mezclas complementarias para compensar déficits específicos.

---

5. NORMALIZACIÓN Y EXPANSIÓN DE CURVAS

* Curvas objetivo definidas en 9 puntos normativos.
* Expansión automática a tamices reales mediante interpolación logarítmica.
* Alineación automática de curvas reales al set master de tamices.
* Adaptación dinámica a diferentes configuraciones de planta.

---

6. ARQUITECTURA DEL SISTEMA

Estructura modular:

* Backend en Flask con Blueprints organizados por dominio.
* Separación en capas: controller, model, utils.
* Gestión de autenticación y sesiones de usuario.
* Persistencia en base de datos estructurada por entidad industrial.

Frontend:

* Visualización comparativa de curvas.
* Generación automática de informes.
* Módulos independientes por funcionalidad (mezclas, mallas, componentes, usuarios).

---

7. CONTENERIZACIÓN Y DESPLIEGUE EN AWS

El sistema se encuentra dockerizado e incluye:

* Dockerfile para construcción reproducible del entorno.
* Separación de dependencias mediante requirements.txt.
* Variables de entorno gestionadas mediante archivo .env.
* Exposición controlada de puertos.

Infraestructura AWS:

* Despliegue en instancia EC2.
* Publicación mediante mapeo de puertos.
* Acceso remoto multiusuario.
* Reinicio automático del contenedor con política “unless-stopped”.
* Aislamiento del entorno respecto al sistema operativo base.

---

8. INTEGRACIÓN CONTINUA (CI)

Se implementa flujo de integración continua:

* Control de versiones mediante Git.
* Versionado estructurado de ramas.
* Automatización de despliegue mediante pipeline.
* Construcción automática de imagen Docker.
* Actualización remota del contenedor en servidor AWS.

Esto garantiza:

* Reproducibilidad del entorno.
* Reducción de errores manuales.
* Trazabilidad de cambios.
* Capacidad de rollback ante fallos.

---

9. COMPLEJIDAD APLICADA

El sistema integra simultáneamente:

* Optimización numérica con restricciones.
* Interpolación logarítmica.
* Minimización multivariable.
* Análisis granulométrico zonal.
* Arquitectura web modular.
* Contenerización.
* Infraestructura cloud.
* Integración continua.

No se trata de un cálculo aislado ni de un script experimental, sino de una solución estructurada de ingeniería computacional aplicada a un entorno industrial real.

---

