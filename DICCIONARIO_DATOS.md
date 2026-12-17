# Diccionario de datos · Prioridad asignada en el triaje de urgencias pediátricas

Conjunto **sintético con finalidad docente**. No contiene personas, muestras ni registros reales.

Una fila por paciente: el primer episodio de urgencias de un niño o niña menor de 14 años, registrado en la pantalla de triaje. Todas las variables, salvo el objetivo, se conocen en el momento de la predicción. Un campo vacío significa que el dato es desconocido.

| Columna | Significado y dominio |
|---|---|
| id_episodio | Identificador administrativo del episodio. |
| forma_llegada | SEM (servicio de emergencias), PROP (medios propios) o DAP (derivado desde atención primaria). |
| turno_llegada | Mañana, Tarde o Noche. |
| edad_meses | Edad en meses cumplidos (0 = menos de un mes). |
| sexo | Niña / Niño. |
| motivo_consulta | Fiebre, Dificultad respiratoria, Vómitos o diarrea, Traumatismo, Dolor abdominal o Erupción cutánea. |
| horas_evolucion | Horas desde el inicio de los síntomas. |
| enfermedad_cronica_compleja | Antecedente de enfermedad crónica compleja: Sí / No. |
| vacunacion_al_dia | Calendario vacunal al día: Sí / No. |
| visitas_urgencias_30d | Visitas previas a urgencias en los 30 días anteriores. |
| antitermico_previo | Sin fiebre referida, No administrado o Administrado (6 h previas). |
| triangulo_evaluacion | Triángulo de evaluación pediátrica: Estable, Un lado alterado o Dos o más lados alterados. |
| temperatura_c | Temperatura axilar (°C). |
| frecuencia_cardiaca_lpm | Frecuencia cardiaca (latidos por minuto). |
| frecuencia_respiratoria_rpm | Frecuencia respiratoria (respiraciones por minuto). |
| saturacion_o2_pct | Saturación periférica de oxígeno (%). |
| signos_deshidratacion | Ausentes, Leves o Moderados-graves. |
| dolor_escala | Dolor de 0 a 10. |
| hoja_triaje_papel | Referencia de la hoja de triaje en papel; casi siempre vacía. |
| prioridad | **Objetivo.** Baja, Media o Alta. |
