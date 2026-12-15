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

## Scope-first educational qualification (NOT_RUN)

README absence is a documentation limitation, not proof of a defect. Before recommending code changes, inspect actual Django settings, installed apps, URL patterns, migrations and existing tests; identify the exercise objective and supported versions. For a verified route, derive expected status/response and persisted effect from source; use a disposable database and native Django test client as appropriate. Alternate implementation is acceptable if the learning objective and documented behavior hold. Missing configuration stays BLOCKED. Do not migrate framework, invent features or introduce architecture gates merely for the course project. [Django testing overview](https://docs.djangoproject.com/en/stable/topics/testing/overview/).

### Auditoria de contrato da API e escopo didático (2026-12-15)

Baseline `88b1fd21612e06d1e94c50d7bd966fa119b670ca`, 132 blobs. [recipes/tests/test_recipe_api.py](https://github.com/Soturine/curso-django-projeto/blob/88b1fd21612e06d1e94c50d7bd966fa119b670ca/recipes/tests/test_recipe_api.py) usa APITestCase e verifica listagem, quantidade, publicação, categoria, JWT e criação/atualização do próprio recurso e recusa de outro proprietário. Não propor reescrever curso ou trocar framework; esses testes são exemplos reais de contrato.

Se houver manutenção, caracterizar comportamento e comparar resposta com estado persistido: receita não publicada não aparece; acesso não autorizado não altera dado; filtros respeitam categoria e política. Não exigir ordem interna de query/serializer ou texto incidental quando contrato é status/campos/efeito. Testes de unidade para validações, integração API/DB local para ownership e E2E autorizado para jornada; fixtures sintéticas. Preservar versão pedagógica e diferenciar exercício de produção. Pesquisar documentação de versão e técnicas atuais apenas quando a atualização for objetivo real ([Django testing](https://docs.djangoproject.com/en/stable/topics/testing/), [DRF testing](https://www.django-rest-framework.org/api-guide/testing/)). Sem testes ou mudança de código. NOT_RUN.
