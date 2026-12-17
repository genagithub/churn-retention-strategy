### 📊 Asignación financiera para retención de clientes en riesgo de churn

#### 🎯 Contexto del problema de negocio
La falta de visibilidad sobre los ciclos de compra y el comportamiento de la cartera genera pérdidas silenciosas de facturación y gastos de retención poco eficientes, al no contar con alertas tempranas de abandono definitivo (churn).

Integrando el histórico transaccional del CRM con métricas de costos y rendimiento aportadas por Marketing, el objetivo es anticipar la caída en la actividad comercial e identificar los segmentos de mayor margen en riesgo crítico con el fin de auditar campañas de retención focalizadas y rentables antes de que la cuenta se pierda.

--- 

#### 💡 Hallazgos clave (insights): Radiografía del abandono
La interpretación del modelo tradujo el historial transaccional de nuestros clientes en reglas claras de comportamiento, permitiendo separar con precisión quiénes mantienen un vínculo saludable, quiénes están en peligro real de fuga y dónde enfocar el presupuesto comercial:
- **La frontera trimestral (base segura):** El 56.4% de nuestros clientes realiza al menos una compra cada 85 días, demostrando un compromiso activo con cero riesgo de abandono. Este hallazgo permite excluir automáticamente a más de la mitad de la base de las campañas de descuentos preventivos, protegiendo el margen de ganancia y enfocándolos únicamente en venta cruzada (cross-selling).
- **Fuga silenciosa de alto valor:** Se identificó un segmento crítico que representa el 5.3% de la base, compuesto por clientes que solían comprar con un ticket promedio alto y regularidad constante, pero que llevan más de 6 meses (182 días) sin actividad. Con un 91% de certeza de abandono definitivo, este grupo requiere intervención inmediata y personalizada de Marketing por su alto impacto en ingresos.
- **gestión de la zona gris (prevención escalable):** El 38.3% restante de los clientes transita una etapa intermedia donde el riesgo de pérdida es gradual y responde a factores variables. Para optimizar la inversión en este segmento, se automatiza la asignación de costos de retención, graduando el presupuesto (bajo o alto) según el valor histórico y el nivel de incertidumbre de cada cliente.

---

#### 🛠️ Enfoque técnico y modelado
La solución traduce la problemática comercial en un entorno analítico controlado mediante la preparación de una matriz de datos históricos libre de filtraciones y el entrenamiento de un algoritmo optimizado para la toma de decisiones:

- **Variable objetivo ordinal:** Se estratificaron del riesgo de abandono en tres niveles críticos (Sin Riesgo, Moderado y Alto) calculados mediante el análisis estadístico de cuantiles sobre los días de inactividad de los clientes.
- **Ingeniería de características relativas:** Se construyeron predictores de alta densidad informativa, como el ritmo excedido y la estabilidad de compra, etc., que capturan el reloj biológico individual de cada cuenta.
- **Algoritmo CART de caja blanca:** Se entrenó un modelo de Árbol de Decisión con balanceo nativo de clases e hiperparámetros controlados para generar reglas de negocio directas, legibles y fácilmente integrables al CRM.

---

#### 🚀 Solución analítica: Plataforma prescriptiva CRM
El resultado final es una aplicación interactiva que transforma las predicciones estadísticas en acciones comerciales automatizada, presentando los resultados mediante una interfaz ejecutiva estructurada en tres funcionalidades clave:

- **Diagnóstico de churn y exploración de cartera:** Expone el impacto histórico del abandono y el nivel de exposición actual, incorporando selectores dinámicos para explorar el volumen de clientes en cada nivel de riesgo y visualizar las fronteras de decisión del modelo.
- **Motor prescriptivo de asignación financiera:** Regla de decisión que calcula el Valor Esperado Neto (VEN) por cuenta, aprobando o rechazando la inversión en incentivos según el retorno financiero proyectado.
- **Priorización automatizada de cuentas (Grid CRM):** A través de una matriz analítica se extrae una muestra del top 5 de clientes de alto valor en riesgo inminente para dirigir campañas de fidelización de pauta pagada o venta consultiva.

---

#### 📌 Propósito: Impacto directo
- **Pauta quirúrgica:** Integrado en los flujos de gestión de clientes (CRM) y Marketing, habilita una ejecución mensual (batch) sobre cuentas con al menos 6 meses de antigüedad, recalculando variables RFM para actualizar el ranking de Valor Esperado Neto (VEN). La aplicación opera como un filtro prescriptivo de capital que restringe los incentivos financieros y campañas pagas únicamente a cuentas rentables, eliminando así el desperdicio presupuestario en segmentos no viables y maximizando el valor de vida del cliente (LTV).
