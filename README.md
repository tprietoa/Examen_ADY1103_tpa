# Evaluación Final Transversal (EFT) — ADY1103
## Plan de Mejora Integral de Monitoreo, Observabilidad y Gobierno FinOps
**Caso de Estudio:** E-commerce / Retail (Sector 4 — Proceso de Checkout y Pasarela de Pagos)  
**Arquitectura Híbrida:** Prometheus · Node Exporter · Grafana OSS · AWS CloudWatch · Amazon SNS

| Campo | Detalle |
| :--- | :--- |
| **Asignatura** | Monitoreo y Observabilidad (ADY1103) |
| **Carrera** | Ingeniería en Infraestructura Tecnológica |
| **Estudiante / Consultora** | Tania Prieto |
| **Sede** | Duoc UC — Sede Puente Alto |
| **Entorno Técnico** | AWS EC2 (Amazon Linux) · Docker Compose · Amazon CloudWatch · SNS |
| **Fecha de Entrega** | Diciembre 2026 |

---

## Declaración de Uso de Inteligencia Artificial

En cumplimiento con los lineamientos de integridad académica de la Evaluación Final Transversal (EFT ADY1103), se declara el uso de herramientas de Inteligencia Artificial Generativa como apoyo técnico y de redacción:

| Campo | Detalle Declarado |
| :--- | :--- |
| **Herramienta utilizada** | Google Gemini (asistente de IA generativa). |
| **Propósito específico** | Apoyo en la depuración de archivos de configuración (`docker-compose.yml`, `prometheus.yml`, `amazon-cloudwatch-agent.json`), optimización de consultas PromQL, validación de métricas frente al Post-Mortem y estructuración ejecutiva del informe técnico. |
| **Prompts representativos utilizados** | • *"Ayúdame a validar la configuración de Prometheus, Node Exporter y Grafana en Docker Compose para recolectar métricas de la API Python en el puerto 5000."*<br>• *"Revisa las capturas de los dashboards de Grafana y CloudWatch para verificar coherencia de unidades, SLA de 99,7% y alertas 5xx."*<br>• *"Revisa documento README técnico al contexto del Post-Mortem de E-commerce / Retail y a los indicadores de la pauta EFT_ADY1103."* |

---

## 1. Introducción

En el sector de E-commerce y Retail digital, la disponibilidad y el rendimiento del proceso de finalización de compra (checkout) y la pasarela de pagos determinan de forma directa los ingresos, la rentabilidad de las campañas de marketing digital y la retención de clientes. Bajo un modelo transaccional de alta concurrencia, incluso degradaciones breves en el último paso de las ventas provocan abandono inmediato de carritos y pérdida irrecuperable de conversión.

El presente informe técnico ejecutivo, elaborado desde el rol de Ingeniería de Observabilidad e Infraestructura, presenta el diseño, implementación y validación de un plan de mejora integral para la plataforma de E-commerce (Sector 4). La solución articula una arquitectura híbrida que combina herramientas Open Source (Prometheus, Node Exporter y Grafana OSS) con servicios nativos de AWS (Amazon CloudWatch, Logs Insights, Metric Filters, Alarmas y Amazon SNS), incorporando un modelo de gobierno financiero FinOps para transformar el monitoreo en una inversión medible y rentable.

---

## 2. Planteamiento del Problema (Análisis Post-Mortem y SLA/SLO Afectados)

Durante un periodo de alta demanda transaccional los servidores principales encargados de procesar la finalización de compras colapsaron. La ausencia total de paneles de monitoreo en tiempo real y de alarmas preventivas impidió al equipo técnico detectar la saturación oportunamente, generando una interrupción crítica de 2 horas continuas.

### 2.1 Síntomas Técnicos e Impacto en el Negocio

* **Caída de la pasarela de pagos:** El servicio de pago dejó de responder, provocando abandono forzado de transacciones independientemente de la cantidad de productos en la cesta o del monto final.
* **Degradación del embudo de ventas:** El porcentaje de peticiones exitosas en el último paso del checkout cayó por debajo del 99,7%, registrando múltiples errores de timeout.
* **Inconsistencia transaccional:** Miles de carritos quedaron estancados en la base de datos sin poder generar la orden de compra ni actualizar el inventario.
* **Saturación silenciosa de cómputo:** El uso de CPU de los servidores alcanzó el **100%** de forma sostenida sin que se emitiera ninguna alerta preventiva al equipo de soporte.
* **Pérdida financiera directa (FinOps):** Las 2 horas de inactividad ocasionaron una pérdida de **$28.500 USD por hora** (**$475 USD por minuto**), totalizando **$57.000 USD** por lucro cesante de carritos abandonados y pérdida de retorno de inversión (ROI) en campañas de marketing digital.

### 2.2 Acuerdos (SLA), Objetivos (SLO) e Indicadores (SLI) Afectados

| Dimensión | SLI (Indicador Medido) | SLA / SLO Comprometido | Estado en Incidente / Simulación SEV-1 |
| :--- | :--- | :--- | :--- |
| **Disponibilidad Checkout** | Tasa de éxito de peticiones de pago (`/api/auth`, `/api/confirm`, `/api/process`) | **SLA $\ge$ 99,7%** de peticiones exitosas (*Error Budget*: 0,3%) | **Incumplido:** caída bajo 99,7% (`72,68%` en simulación SEV-1; `100%` errores `5xx` en pico). |
| **Rendimiento (Latencia)** | Tiempo de respuesta percentil 95 (`p95`) por endpoint del *checkout* | **SLO p95 $\le$ 1,0 s** (preventivo) / **$\le$ 2,5 s** (crítico) | **Incumplido:** escalamiento severo entre `9,10 s` y `9,70 s` provocando *timeouts*. |
| **Infraestructura (Host)** | Uso porcentual de CPU del servidor EC2 (Node Exporter) | **SLO CPU < 70%** normal / **< 85%** crítico | **Post-Mortem:** `100%` sostenido sin alerta. **SEV-1 simulado:** `2,2%` (fallo aislado en capa app). |
| **Saturación Interna** | Rezago de cola Kafka (*Lag*), Pool BD y carritos estancados | **SLO Kafka Lag < 1.000** mensajes sin acumulación sostenida | **Incumplido:** crecimiento lineal continuo superando `25.000` mensajes acumulados. |
| **Impacto Económico** | Valor económico del carrito en riesgo y artículos promedio por pedido | Visibilidad en tiempo real (0 puntos ciegos financieros) | **Post-Mortem:** `$57.000 USD` perdidos en 2 h. **Simulación:** picos de `~$800K` en riesgo (`6` ítems/pedido). |

---

## 3. Objetivos de la Observabilidad

1. **Eliminar la ceguera operativa:** Implementar telemetría en tiempo real que integre los tres pilares de monitoreo (infraestructura, aplicación/negocio y costos) sobre un entorno híbrido.
2. **Proteger el SLA del 99,7% en el checkout:** Detectar tempranamente anomalías de latencia `p95`, errores HTTP `5xx`, saturación de CPU y rezago en colas antes de que deriven en caídas prolongadas.
3. **Visibilizar el impacto económico en vivo:** Cumplir el requerimiento del Post-Mortem monitoreando el valor económico en riesgo y el promedio de artículos por pedido ante cualquier degradación.
4. **Automatizar el alertamiento proactivo:** Reducir el MTTD (Tiempo Medio de Detección) mediante CloudWatch Metric Filters, Alarmas y notificaciones automáticas vía Amazon SNS.
5. **Establecer gobierno FinOps:** Categorizar el 100% de los recursos AWS mediante etiquetado estándar y justificar matemáticamente la relación costo-beneficio frente a las pérdidas de `$57.000 USD`.

---

## 4. Desarrollo de la Solución

### 4.1 Arquitectura Integral y Correlación de los Tres Tipos de Monitoreo

La arquitectura propuesta correlaciona los tres tipos de monitoreo exigidos:
1. **Monitoreo de Infraestructura:** Mediante **Node Exporter** y **Prometheus** para vigilar CPU, RAM y saturación del host EC2.
2. **Monitoreo de Aplicación y Negocio:** Mediante el endpoint `/metrics` de la API Python y el envío de `transactions.log` a **CloudWatch** para medir errores `5xx`, latencia `p95`, tasa de éxito de pagos y valor económico en riesgo.
3. **Monitoreo de Costos (FinOps):** En **AWS CloudWatch** mediante etiquetado estructurado y seguimiento financiero de 4 semanas.

```mermaid
flowchart LR
    subgraph EC2["Instancia AWS EC2 (Host Producción - E-commerce)"]
        APP["API Checkout Python (app.py :5000)<br/>/metrics + transactions.log"]
        LOAD["Generador de Carga<br/>(load_generator.py)"]
        CW_AGENT["Amazon CloudWatch Agent"]
        
        subgraph DOCKER["Docker Network: observabilidad_net"]
            NE["Node Exporter<br/>(:9100)"]
            PROM["Prometheus<br/>(:9090 | TSDB 15d / 512MB)"]
            GRAF["Grafana OSS<br/>(:3000 | TZ America/Santiago)"]
        end
    end

    subgraph AWS["Servicios Nativos AWS (us-east-1)"]
        LOGS["CloudWatch Log Group<br/>/eft/ecommerce/transactions (Retención 7d)"]
        MF["Metric Filter<br/>EFT-Errores-5xx-Checkout"]
        ALARM["CloudWatch Alarm<br/>Umbral 5xx"]
        SNS["Amazon SNS<br/>Notificación Correo"]
        DASH3["CloudWatch Dashboard 3<br/>EFT-Observabilidad-FinOps-Ecommerce"]
    end

    LOAD -->|Tráfico HTTP| APP
    PROM -->|Scrape 5s /metrics| APP
    PROM -->|Scrape 10s| NE
    GRAF -->|PromQL| PROM
    APP -->|Escribe logs| CW_AGENT
    CW_AGENT -->|Envío seguro| LOGS
    LOGS --> MF --> ALARM --> SNS
    LOGS --> DASH3
    MF --> DASH3
```

Esta correlación resulta crítica para el diagnóstico: cuando el **Dashboard 2** muestra caída del SLA bajo `99,7%` (estado `DEGRADADO`), el equipo SRE contrasta inmediatamente el **Dashboard 1** (CPU vs. errores `5xx` y Kafka Lag) para determinar si debe escalar hardware o intervenir la pasarela de pagos, mientras **CloudWatch Logs Insights** entrega la traza exacta del error y el **Dashboard 3** cuantifica el costo operativo.

| Componente | Tecnología / Puerto | Rol en la Arquitectura | Justificación SRE / FinOps |
| :--- | :--- | :--- | :--- |
| **Motor de Métricas** | Prometheus (`:9090`) | Scraping *pull* cada `5s` (API), `10s` (Host) y `15s` (Self). | Retención TSDB acotada a `15d` y `512 MB`; protege disco EBS. |
| **Monitor de Host** | Node Exporter (`:9100`) | Telemetría de CPU, memoria, red y disco del host EC2. | Evita repetición de saturación silenciosa de CPU al `100%`. |
| **Visualización OSS** | Grafana OSS (`:3000`) | Dashboards 1 (Infraestructura) y 2 (Negocio), TZ Chile. | Costo `$0` en licencias; volúmenes persistentes Docker. |
| **Ingesta de Logs** | CloudWatch Agent | Despacho continuo de `transactions.log` a CloudWatch Logs. | Retención fijada en `7 días` para optimizar gasto en AWS. |
| **Alertas y FinOps** | Metric Filter + Alarm + SNS | Conteo de errores `5xx`, alarma y correo automático. | Reduce MTTD de `2 horas` a menos de `2 minutos`. |

---

### 4.2 Propuesta de Umbrales de Alerta Basados en SLA (99,7%)

Dado que el E-commerce pierde **$475 USD por cada minuto de caída** (`$28.500 USD/hora`) y su SLA comprometido exige **$\ge$ 99,7%** de éxito en pagos, se diseñó un esquema de semaforización y umbrales escalonados:

| Indicador / Métrica | Normal (Verde) | Preventivo (Amarillo) | Crítico / SEV-1 (Rojo) | Fundamento Técnico / Negocio |
| :--- | :--- | :--- | :--- | :--- |
| **Tasa de Éxito de Pagos** | $\ge$ 99,7% | 99,0% – 99,69% | < 99,0% (`DEGRADADO`) | Alineado directamente con el SLA de `99,7%` del Post-Mortem. |
| **Errores HTTP 5xx (API / Logs)** | 0% (0 eventos) | > 0,3% o $\ge$ 3 eventos/min | $\ge$ 1% o $\ge$ 5 eventos/min (Alarma SNS) | Superar `0,3%` agota el *Error Budget* comprometido del *checkout*. |
| **Latencia p95 Checkout** | < 1,0 s | 1,0 s – 2,5 s | > 2,5 s (*Timeout* inminente) | Evita abandono de carritos y acumulación en BD antes del colapso. |
| **Uso de CPU Host EC2** | < 70% | 70% – 85% | > 85% sostenido | Da margen de reacción antes de llegar al `100%` del Post-Mortem. |
| **Rezago Cola Kafka (Lag)** | < 500 msgs | 500 – 2.000 msgs | > 2.000 msgs crecientes | Detecta estancamiento de órdenes y actualización de inventario. |

---

### 4.3 Métricas de Infraestructura, Configuración Comentada y Consultas PromQL

El stack Open Source se desplegó en la instancia EC2 mediante Docker Compose (`infraestructura/docker-compose.yml`) en la red aislada `observabilidad_net`, montando `prometheus/prometheus.yml` en solo lectura y habilitando `extra_hosts: ['host.docker.internal:host-gateway']` para recolectar la telemetría del simulador Python (`:5000`). El 100% de los archivos de configuración se entregan comentados línea por línea en este repositorio.

> **Evidencia — Prometheus Targets en Estado `UP`:**  
> <img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/0d74956f-bc3d-470f-b2c1-4c49473f83f6" />
  
> *(Muestra `ecommerce_api`, `node_exporter` y `prometheus` en estado `UP` con tiempos de scrape entre `3 ms` y `12 ms`.)*

Para el aislamiento rápido de fallas de infraestructura y aplicación se construyeron y validaron las siguientes **3 consultas optimizadas en PromQL**:

1. **Uso de CPU del Host EC2 (%)** *(detecta saturación de cómputo)*:
```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
```

2. **Tasa de Errores Críticos HTTP 5xx por Endpoint (%)** *(aísla fallos de pasarela)*:
```promql
100 * (sum by (endpoint) (rate(http_requests_total{status=~"5.."}[1m])) / clamp_min(sum by (endpoint) (rate(http_requests_total[1m])), 1e-9))
```

3. **Latencia Percentil 95 (`p95`) por Endpoint del Checkout** *(detecta timeouts)*:
```promql
histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[1m])))
```

---

### 4.4 Instrumentación, Logs y Dashboards de Grafana (Validación SEV-1)

La aplicación Python (`app.py`) expone métricas personalizadas en formato OpenMetrics en `/metrics` y registra cada transacción en `transactions.log`. Al activar el modo incidente mediante `POST /simulate_downtime` (`ACTIVO - SEV-1 SIMULATED`) con tráfico de `load_generator.py` en **Sector 4 (E-commerce)**, los dashboards reaccionaron inmediatamente:

* **Dashboard 1 — `01 - Infraestructura E-commerce (Operaciones)`:** Mostró CPU estable en **`2,2%`** (descartando cuello de botella de hardware), errores HTTP `5xx` al **`100,0%`** en `/api/auth`, `/api/confirm` y `/api/process`, latencia `p95` entre **`9,10 s` y `9,70 s`** (eje Y: *Tiempo de respuesta*) y rezago de Kafka superando los **`25 K`** mensajes.
* **Dashboard 2 — `02 - Negocio E-commerce (Conversión y Checkout)`:** Reflejó caída de la Tasa de Éxito de Pagos a **`72,68%`** (bajo el SLA de `99,7%`), alerta visual **`DEGRADADO`**, **`6`** artículos promedio por pedido, valor económico del carrito en riesgo con picos cercanos a **`$800K`** y aumento sostenido de compras fallidas por minuto.

> **Evidencia — Dashboard 1 (Infraestructura):**  
<img width="1353" height="722" alt="image" src="https://github.com/user-attachments/assets/b2c06923-0915-4246-a154-d209863b0534" />


> **Evidencia — Dashboard 2 (Negocio):**  
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/7e26567b-619d-45da-852b-c1cb047881b1" />


---

### 4.5 Centralización en AWS CloudWatch, Alarmas y Notificaciones SNS

Mediante `cloudwatch/amazon-cloudwatch-agent.json` se configuró la ingesta continua de `transactions.log` hacia el Log Group **`/eft/ecommerce/transactions`** (stream `{instance_id}-transactions`) con retención de **`7 días`**. Sobre este flujo se implementaron:

* **Metric Filter (`EFT-Errores-5xx-Checkout`):** Procesa en tiempo real los logs transaccionales para extraer y cuantificar eventos HTTP `5xx` como métrica personalizada.
* **Alarma Operativa y Amazon SNS:** Evaluación continua del filtro de errores `5xx`, disparando notificaciones automáticas por correo electrónico al equipo de soporte al superar el umbral crítico.
* **Dashboard 3 (`EFT-Observabilidad-FinOps-Ecommerce`):** Tablero unificado en AWS CloudWatch con 4 widgets: evolución de errores `5xx` frente al umbral rojo, tabla de trazas detalladas vía **CloudWatch Logs Insights** y dos paneles de seguimiento de costos FinOps de las últimas 4 semanas (**`$16.128,111 USD`** de línea base analizada).

> **Evidencia — Metric Filter, Alarma CloudWatch y Notificación SNS:**  
*Congifuración Alerta SNS*
<img width="1362" height="717" alt="image" src="https://github.com/user-attachments/assets/a9aa90c4-6b28-4890-8cc0-39ee9ef9e731" />

*Evidencia de notificación al correo*
<img width="1358" height="724" alt="image" src="https://github.com/user-attachments/assets/ac821552-fcab-495e-a8a0-c6c75f31d163" />


> **Evidencia — Dashboard 3 (CloudWatch y FinOps):**  
<img width="1360" height="720" alt="image" src="https://github.com/user-attachments/assets/d7df2f86-4367-4dc3-b54c-cbb184bbb84b" />

<img width="1360" height="722" alt="image" src="https://github.com/user-attachments/assets/74561648-4600-4c7c-9f4e-90f2e0c02d00" />

---

### 4.6 Estrategia FinOps: Etiquetado (Tagging) y Análisis Costo-Beneficio

Para asegurar la atribución exacta de gastos en la nube (*Showback/Chargeback*), se aplicó una taxonomía estándar de **5 etiquetas obligatorias** en la instancia EC2, el Log Group `/eft/ecommerce/transactions` y recursos asociados: **`Project`**, **`Environment`**, **`CostCenter`**, **`Owner`** y **`Service`**.

> **Evidencia — Taxonomía de Etiquetas FinOps en AWS:**  
<img width="1360" height="725" alt="image" src="https://github.com/user-attachments/assets/4e78cd36-2771-4b9e-9af2-86a880189b0a" />
<img width="1359" height="724" alt="image" src="https://github.com/user-attachments/assets/b6336438-f7e8-427d-bfe8-bcd341149290" />
<img width="1356" height="720" alt="image" src="https://github.com/user-attachments/assets/8632057a-18be-4aff-9cd8-2ff0e436bb68" />


#### Proyección Financiera vs. Pérdidas del Post-Mortem

| Concepto / Recurso | Detalle Técnico / Optimización FinOps | Costo Mensual Est. (USD) | Costo Anual Est. (USD) |
| :--- | :--- | :---: | :---: |
| **Instancia EC2 (Stack OSS)** | `t3.small` / `t4g.small` (Prometheus + Grafana + Node Exporter) | $15,00 | $180,00 |
| **Volumen EBS (gp3)** | 20 GB con tope TSDB Prometheus (`15d` / `512 MB`) | $1,60 | $19,20 |
| **Licencias Prometheus / Grafana** | Software Open Source (Grafana OSS + Prometheus) | $0,00 | $0,00 |
| **AWS CloudWatch Logs & Insights** | Ingesta `transactions.log` + retención estricta `7 días` | $5,50 | $66,00 |
| **CloudWatch Dashboard + Alarma + SNS** | 1 Dashboard ($3) + 1 Metric Filter/Alarma ($0,10) + SNS | $3,50 | $42,00 |
| **TOTAL INVERSIÓN OBSERVABILIDAD** | **Costo operativo total proyectado del entorno híbrido** | **$25,60 USD/mes** | **$307,20 USD/año** |

* **Relación Costo-Beneficio y ROI:** El costo anual completo de la plataforma de observabilidad (**`$307,20 USD/año`**) representa apenas el **`0,54%`** de la pérdida generada por un único incidente de 2 horas (**`$57.000 USD`**). Evitar un solo incidente equivalente genera un retorno sobre la inversión (**ROI**) superior a **`18.450%`**.
* **Punto de equilibrio (*Payback*):** A una tasa de pérdida de `$28.500 USD/hora` (`$475 USD/minuto`), la inversión anual completa de observabilidad (`$307,20 USD`) se amortiza evitando tan solo **39 segundos** de caída de la pasarela de pagos.

---

## 5. Conclusiones

La implementación de esta arquitectura de observabilidad híbrida demuestra que es posible erradicar la ceguera operativa en plataformas críticas de E-commerce sin incurrir en altos costos de licenciamiento. Al combinar la recolección de alta frecuencia en **Prometheus/Grafana OSS** con la centralización de logs y alertas en **AWS CloudWatch/SNS**, el equipo técnico pasa de un modelo reactivo —donde el fallo se descubría tras 2 horas por reclamos de clientes— a un modelo proactivo capaz de detectar anomalías en menos de un minuto.

En un escenario equivalente al Post-Mortem, el modelo implementado habría disparado alertas preventivas en el **Dashboard 1** al superar el `70%` de CPU o `1,0 s` de latencia `p95`, activado la alarma SNS `EFT-Errores-5xx-Checkout` al primer pico de errores y expuesto en tiempo real en el **Dashboard 2** el monto de carritos en riesgo. Desde la perspectiva ejecutiva FinOps, invertir **`$25,60 USD` mensuales** para proteger un flujo que pierde **`$475 USD` por minuto** constituye una decisión financiera indiscutible para garantizar la continuidad del negocio y la retención de clientes.

---

## 6. Estructura del Repositorio

```text
observabilidad-eft/
├── README.md                                  # Informe técnico ejecutivo (este archivo)
├── infraestructura/
│   └── docker-compose.yml                     # Stack Prometheus + Node Exporter + Grafana OSS
├── prometheus/
│   └── prometheus.yml                         # Targets y frecuencias de scraping (5s / 10s / 15s)
├── cloudwatch/
│   ├── amazon-cloudwatch-agent.json           # Configuración de ingesta y retención (7 días)
│   └── cloudwatch-dashboard.json              # Definición JSON del Dashboard 3
├── grafana/
│   ├── 01-infraestructura-ecommerce.json      # Dashboard 1 exportado desde Grafana
│   └── 02-negocio-ecommerce.json              # Dashboard 2 exportado desde Grafana
└── evidencias/
    ├── 01-prometheus-targets.png
    ├── 02-grafana-infraestructura.png
    ├── 03-grafana-negocio.png
    ├── 04-cloudwatch-dashboard-finops.png
    ├── 05-cloudwatch-metric-filter-sns.png
    └── 06-finops-tagging-aws.png
```
