# Qué puedo estudiar — propuesta conceptual

Prototipo de un buscador de oferta educativa pública en Uruguay, pensado para familias, jóvenes y personas adultas.

**No es un sitio oficial de la ANEP.** Es una propuesta conceptual de María Eugenia Guerrero.

Sitio: https://eugem0.github.io/quepuedoestudiar/

## De dónde salen los datos

| Sección | Qué hay | Fuente |
|---|---|---|
| Planes de la ANEP | 45 planes (DGEIP 13, DGES 9, DGETP-UTU 14, CFE 8, CODICEN 1), con fichas en lenguaje simple | https://pcentrales.anep.edu.uy/oferta-educativa (una página por plan) |
| Apoyos (dispositivos) | 22 programas; 12 con ficha, 10 solo con enlace | https://pcentrales.anep.edu.uy/dispositivos |
| Carreras terciarias de UTU 2027 | 445 carreras en 130 centros de los 19 departamentos, con tipo y turno. **Filtradas por departamento** | Planilla oficial que carga https://www.utu.edu.uy/ofertaeducativa-2027/ (descargada el 17/12/2026). Descripción de cada carrera: https://eduterciaria.utu.edu.uy/carreras/ |
| Cursos y talleres de la DEJA | Montevideo: 241 cursos en 62 lugares. Interior: 221 cursos en 129 lugares de 17 departamentos | Planillas "Oferta Montevideo web" y "Oferta Educativa Interior 2026", enlazadas desde https://www.anep.edu.uy/codicen/dsie/deja/oferta |
| Mapa de centros | Enlace para buscar centros cercanos | https://sig.anep.edu.uy/siganep |

Reglas aplicadas a las planillas de la DEJA: se excluyen cursos en cárceles (INR), INISA y lugares de internación; filas que no son cursos (dirección, coordinación, educadores, intérpretes); nombres de docentes y correos. Se limpian horarios (notas internas de coordinación) y teléfonos.

Revisado el 3–4/12/2026.
