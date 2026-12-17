# Foto del Éxito (FDE) Agnóstica e Independiente de Plataforma (FDE 010)

> **Dossier Ejecutivo y Técnico de Arquitectura, Contratos Canónicos, SQLMesh Autónomo y Persistencia Multi-Tenant**

🌐 **Dossier Interactivo Online:** [https://aldocruzromero.github.io/fde-agnostic-architecture/](https://aldocruzromero.github.io/fde-agnostic-architecture/)

---

## 🎯 Resumen Ejecutivo

Con la especificación **FDE 010**, se completó la refundación e independencia total de la **Foto del Éxito (FDE)** en la plataforma Teamcore, transformando un sistema históricamente acoplado al monolito Django (`tc-2.0`) y a scheduled queries de 30.000 líneas en BigQuery (`tablas_fde`), en un ecosistema desacoplado, multi-tenant y agnóstico de la procedencia de datos.

### 🗺️ Repositorios y Pull Requests Principales:
1. **Microservicio Backend:** [ENG-Teamcore4-0/tc4-fde PR #7](https://github.com/ENG-Teamcore4-0/tc4-fde/pull/7) *(7/7 checks de CI en verde)*
2. **Motor de Datos SQLMesh:** [ENG-Teamcore4-0/tc4-fde-data-pipeline PR #1](https://github.com/ENG-Teamcore4-0/tc4-fde-data-pipeline/pull/1) *(17 modelos SQLMesh / 47 tests en DuckDB)*
3. **Consumidor Móvil:** Backend Go (`tc-mobile-backend/tc_mobile_goals`) validado al 100%.

---

## 📊 Principales Logros y Métricas

- **6 / 6 KPIs Cubiertos:** Promoción, SOD (Exhibiciones), SOS (Facing), Precio, Material POP y Presencia (OSA).
- **Paridad Matemática al 16° Decimal:** Verificada contra BigQuery en `softys_mx` para el Local `S2` (`0.9130178771929826`).
- **Resiliencia Outbox-JetStream:** `FdeResultadoConsumer` idempotente ante reintentos y replay con garantía de *un efecto lógico por revisión* (R7).
- **Protocolo de Rollback < 5 Minutos:** Documentado en `docs/operations/corte-y-rollback-fde-autonomo.md` sin pérdida de históricos.
- **Decomiso Seguro:** 0 dependencias externas en `tc4-data-pipeline` confirmadas para retiro limpio.

---

**Autor:** Aldo Cruz Romero  
**Fecha:** Diciembre 2026  
**Organización:** Teamcore Engineering
