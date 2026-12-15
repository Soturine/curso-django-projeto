# Adaptive engineering and evaluation review — curso-django-projeto

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata, not full source/runtime audit.

## Observed baseline
README não localizado na consulta; manage.py foi inspecionado e identifica Django com configuração de ambiente. Escopo educacional sugerido pelo nome, não comprovado integralmente.

## Method selection and rationale
Characterization testing antes de mudanças; testes nativos Django para contratos HTTP, configuração, persistência e autorização quando aplicável. BDD/ATDD leve para comportamentos entendidos, sem exigir arquitetura pesada.

## Candidate qualification scenarios
Após mapear apps e URLs reais, selecionar uma jornada existente e comparar resposta, efeito no banco e permissões. Ambiente faltante deve ser explicitado; testar com banco descartável e dados fictícios.

## Boundaries and next evidence
Não afirmar cobertura ou funcionalidades sem ler os apps. Não expor .env ou segredos, não executar migrações em banco real, não modernizar curso automaticamente.

## Adaptive lifecycle decision
Before material changes inspect actual code, requirements, tests, decisions and risk. Compare current approach, alternatives (including new ones), hybrid and simplification/no change. Research current primary sources when material; record date/version, evidence, fit, cost and limits. No fixed registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit capability versus essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test benign and negative controls, distinguish actual evidence from mock, qualify the grader. Reassess when evidence changes. Use smallest sufficient process; no new dependencies or universal gate. All scenarios NOT_RUN.

## Research leads (recheck at adoption)
- https://docs.djangoproject.com/en/stable/topics/testing/
- https://agilealliance.org/glossary/atdd/
