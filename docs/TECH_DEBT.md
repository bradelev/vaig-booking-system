# Deuda técnica

Items pendientes detectados durante el workflow `/wf`. Cada item se resuelve seleccionándolo en la fase 0 de `/wf` o en una tarea dedicada.

---

### [2026-06-08] Worktrees huérfanos sin limpiar en .claude/worktrees/
**Prioridad**: media
**Archivo**: `.claude/worktrees/VBS-123`, `.claude/worktrees/VBS-193`, `.claude/worktrees/VBS-227`
**Descripción**: Tres worktrees de sesiones `/wf` anteriores quedaron registrados y en disco; sus Phase 9 nunca corrieron `git worktree remove`. El lint de la raíz recoge sus archivos y reporta 2 errores `setState synchronously within an effect` (en `VBS-123/src/components/backoffice/sesiones/`), ajenos al código de `src/`.
**Criterio de aceptación**: `git worktree list` muestra solo la raíz; `.claude/worktrees/` vacío; `npm run lint` no reporta errores provenientes de worktrees.

### [2026-06-08] Conteo de migraciones desactualizado en README
**Prioridad**: baja
**Archivo**: `README.md` (líneas ~27, ~217, ~301)
**Descripción**: El README declara "58 migrations" pero hay ~75 archivos en `supabase/migrations/`. El conteo quedó congelado hace varias iteraciones.
**Criterio de aceptación**: el número en las tres ubicaciones del README coincide con `ls supabase/migrations/*.sql | wc -l`.
