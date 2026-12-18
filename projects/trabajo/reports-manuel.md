---
area: trabajo
status: 🟡 en marcha
priority: alta
updated: 2026-11-08
---

# Sistema de reports mensuales para Manuel

## Objetivo
Dar visibilidad real del trabajo de Adrián ante Manuel. Manuel prefiere todo por escrito/impreso — el email es poco eficaz con él.

## Próxima acción
Seguir usando `/report-comercial` cada semana — tercer uso end-to-end completado el 21 ago (con los tres comerciales de Aura a la vez). 3 semanas guardadas (8 jul, 27 jul, 21 ago), siguen faltando las intermedias — cuando haya 3-4 semanas seguidas, montar el primer report mensual real.

## Acciones / Tareas
- [x] Arrancar el tracker semanal (2026-07-08, primera semana con Aura activa) — `knowledge/mpc-group/reports-comerciales/`
- [x] Codificar el informe semanal como skill (`/report-comercial`, `.claude/commands/report-comercial.md`) — cabecera corporativa con logo real de MPC Group (`knowledge/mpc-group/assets/mpc-group-logo.jpg`) y colores exactos del logo (12 jul 2026)
- [x] Probar `/report-comercial` con datos reales de una semana nueva (27 jul 2026 — primer caso end-to-end con clasificación de calidad de visitas por Oskar, exportado también a PDF en `Desktop/MPC Group/Comité dirección/`)
- [ ] Aclarar con Eduardo el descuadre entre visitas reportadas por el equipo y visitas registradas en Dynamics/Power BI (persiste: el 27/07 el equipo reportó 21 visitas vs 5 en Power BI, rangos de fecha no coinciden)
- [ ] Validar formato del informe semanal con Manuel
- [ ] Diseñar propuesta de formato del report mensual (escrito/impreso) — pendiente de acumular 3-4 semanas

## Informe de tracción para el socio inversor de Manuel — Aura + Pórtico (21 ago 2026)
Nuevo tipo de documento: Manuel pidió un informe que él mismo comparte con su socio inversor/capitalista, combinando Aura Condomina y Pórtico Plaza II (hasta ahora el `informe-inversores` solo existía para un proyecto, ver el del 8 jul de Aura). Construido sobre el reporte semanal (`2026-08-21.md`) pero con datos agregados y **sin nombres de clientes ni detalles personales** — mismo criterio que el informe de julio.

Contenido final tras varias rondas de ajuste de Adrián: 8 ventas reales en Aura (14,8% del objetivo de 54, en 6 semanas) y 10 en Pórtico con el mismo protagonismo visual; ratio visita/venta destacado como señal de calidad de proyecto; de dónde vienen las 18 ventas combinadas (83,3% red propia); 10 de esas 18 son internacionales pese a que Aura no se ha lanzado fuera todavía; pipeline de seguimiento por proyecto sin nombres; hito de financiación CaixaBank de Pórtico. Sin nota de confidencialidad al pie, con logo real de MPC Group arriba.

**Guardado en `knowledge/mpc-group/reports-comerciales/2026-08-21-informe-inversor-aura-portico.html/.pdf`. Enviado por Adrián — confirmado.**

**Lección de formato aprendida esta sesión:** los PDFs exportados con Chrome headless no deben partir una tabla/caja a mitad entre dos páginas — aplicar `break-inside: avoid` por defecto en las plantillas nuevas y comprobar siempre el PDF renderizado, no solo el HTML (memoria guardada en el sistema de Bruce: `feedback_pdf-evitar-saltos-pagina-a-mitad-bloque.md`).

## Informe ad hoc — Leads/campañas Aura/Pórtico/Nature Views (17 ago 2026)
Manuel pidió por email una evaluación detallada de leads, visitas, ventas, inversión y coste por lead/visita/venta de las tres campañas activas desde el lanzamiento de Aura (2 jul), distinto del report semanal habitual. Construido cruzando 2 PDFs de Meta Ads Manager + Power BI/Dynamics, con 3 huecos de medición explicitados en el propio informe (periodo no homogéneo, sin atribución venta→campaña específica, Aura sin desglose por sub-campaña). Guardado en `~/bruce/knowledge/mpc-group/reports-comerciales/2026-08-17-leads-campanas-aura-portico-nature-views-manuel.html/.pdf`. **No enviado a Manuel todavía** — Adrián lo revisa primero.

## Notas
- Objetivo de fondo: que Manuel vea el trabajo real de Adrián, no solo resultados.
- El tracker semanal es el input para este report — se guarda un archivo por semana con datos manuales del equipo + Power BI, y una tabla resumen para ver evolución sin reconstruir nada.
- Las "visitas programadas" (ej. 15 para la semana del 8 jul) son un dato que reporta el equipo directamente, no algo que se pueda cruzar con Power BI.
- Colores de marca MPC Group (muestreados del logo real, no aproximados): navy `#0E3C89`, azul `#43BBED`, ámbar `#FFB71C`. Reutilizables en cualquier otro documento corporativo.

## Comité de Dirección 5 oct 2026 — cierre de septiembre
PDF en la carpeta del Comité (2 págs.) + valoración de Atlas actualizada (1 pág.) + comparativa de Edu (docx). 4 ventas (1,10 M€, todas directas, comisión 5% = 55.135 €), ratio visita-venta 17%. Criterio: en el comité no se contrapone Power BI con las ventas "reales".
- **Resultado (5 oct):** "todo bien". Precios de Aura se mantienen; precio de lanzamiento también tras la venta 25; Fernando con margen hasta 350k.

- **19 oct 2026 — Comité del 20 oct:** PDF en la carpeta del Comité (2 págs.), lo envía Adrián (no asiste, está en Bratislava). Venta A2H, 3 decisiones (reserva 3k, Reside, precio de los 1D), Pórtico (Ronald, Lola y Julio).
- **19 oct 2026 (tarde) — Visitas corregidas:** 5 reales (Aura 4 · Pórtico II 1) frente a 1 en Power BI. En el PDF van a secas (indicador, tabla y punto de atención); PDF sustituido con el mismo nombre.

## 26 oct 2026
- Propuesta de formato ágil del comité (PDF 2 págs. + plantilla Word por área) en ~/Desktop/MPC Group/Comité dirección/. Pendiente: visto bueno de Adrián (hora límite 14:00, prueba de 4 comités) y envío a Manuel.

## 27 oct 2026
Entregables para Manuel: "La IA como jefe de gabinete del CEO" + anexo práctico, y "Programa de impulso a agencias" (carpeta del Comité). Siguiente: plan comercial 8-10 ventas/mes (canal de inversores y packs; presupuesto de marketing ~250k €/año).

## 29 oct 2026
- Comité del lunes 2 nov: se prepara el viernes 30 y se envía ese día, con la plantilla de una página y la tabla de seguimiento de acuerdos. La propuesta de comité ágil (26 oct) todavía no se le ha entregado a Manuel: la idea es entregársela con el resumen y que este sea el primer comité de la prueba de 4.

## 30 oct 2026 — Comité del 2 nov preparado
- Área de Comercial y Marketing en el formato ágil (para decidir, bloqueos, estado), con anexos de lonas y Linkasoft. Son 3 páginas.
- PDF: `~/Desktop/MPC Group/Comité dirección/Comité de Dirección — Comercial y Marketing 2 nov.pdf`.
- Siguiente: el report de leads de septiembre y octubre (Oskar y María), pendiente de saber si es para Manuel o interno.
- 30 oct (noche): **documento de leads de septiembre y octubre**, aparte y para hacerlo público: "Leads septiembre-octubre — Total, por promoción y por comercial 2 nov.pdf".
  - ≈97 activos de 2.480.
  - Conversión de visita a venta: Oskar 33 % (4 ventas con 12 visitas), María 14 %.
  - El comité se queda en 3 páginas.

## 8 nov 2026 — Comité del 9 nov y reunión con Manuel
- 7 documentos en `bruce/knowledge/mpc-group/reports-comerciales/2026-11-09-reunion-manuel/`.
- Balance de 2026: 26 ventas reales (Power BI 22), +186.589 €.
- En el comité: 9 visitas en la semana (3 de Aura fuera del CRM). Revistas sin opinión.

## 9 nov 2026
- Comité y reunión con Manuel hechos. Dirección OK; detalles pendientes de Adrián. 26 ventas, valoradas como mal resultado.

## 11 nov 2026
- Informe anual "Acciones y gestiones 2026: Comercial y Marketing", borrador v2 (5 págs., `~/Desktop/Bruce/00 En curso/`). Manuel le dijo a Adrián que dirige los dos departamentos "de forma estratégica y no impulsiva" → apartado 1 con 6 principios y pruebas. Representación de MPC: 15 actos, 9 días fuera. Pendiente: respuestas de Adrián (Alfonso X, New Orleans, Utrecht, Pórtico II mayo/junio, Manu), portada de 1 página → auditor → 01 Dirección.

- **23 nov 2026:** comité celebrado. Notas manuscritas transcritas en `knowledge/mpc-group/reports-comerciales/2026-11-23-comite/notas-comite-23nov.md`. Faltan por aclarar el Plan 20K, las disponibilidades y la personalización de Pórtico II.

## 11 dic 2026
- Comité del 14 dic en la carpeta del Comité (1 pág.): Power BI 29/11-05/12, 194 CP, 4 visitas, 2 oportunidades, 1 venta, inversión en medios 3.500 €. Sin niveles de leads (decisión de Adrián). La Moleta 12: informe de compra del suelo 🟢 en Bruce/01 Dirección, no va al comité.


## 14 dic 2026
- La Moleta 12: Eduardo envía su estudio (15,5 % con su tarifa, 14,1 % a la mediana por m² útil). Nuestra v1 del 11 dic tenía dos errores (descontaba un IVA que Idealista no incluye y comparaba m² construidos con zonas comunes): pasa a 99 Archivo. v2 (2 págs., auditada 🟢) en 01 Dirección: viable si el 3D se vende a una media ≥351.000 € + IVA. Pendiente: enviarla a Manuel.

## 18 dic 2026
- Report del comité del 21 dic en la carpeta del Comité (🟡 corregido). Adrián de vacaciones del 21/12 al 3/01; el comité se celebra sin él. 29 ventas en 2026, a falta de la de Pilar Segura.
