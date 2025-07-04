# Guia de Reutilização do SAFe Diary

Este documento apresenta informações essenciais para equipes que desejam reaproveitar o projeto **SAFe Diary**, seja total ou parcialmente. Aqui você encontrará requisitos, visão geral da arquitetura, descrição funcional e detalhes sobre o código.

## 1. Requisitos Funcionais e Não Funcionais

### Funcionais
- Cadastro de usuários e autenticação.
- Registro de desafios relacionados à adoção do SAFe (Scaled Agile Framework).
- Registro de ocorrências associadas a cada desafio.
- Proposição de soluções para os desafios registrados.
- Pesquisa de desafios por meio de descrição em linguagem natural.
- Área administrativa para aceitar ou rejeitar ocorrências e soluções.

### Não Funcionais
- Aplicação web desenvolvida em **Python 3** e **Django 5**.
- Banco de dados padrão SQLite (pode ser substituído por outro via configuração do Django).
- Interface baseada em **Bootstrap 5**.
- Código organizado para favorecer manutenibilidade e seguir princípios de design (ex.: divisão em *services* e *forms*).

## 2. Visão Geral da Arquitetura

O projeto segue a estrutura típica de aplicativos Django:

- `safeproj/core/models.py` contém os modelos de domínio: `SAFeChallenges`, `Ocurrence` e `Solution`, além do enumerador `StatusChoices`.
- `safeproj/core/forms.py` centraliza os formulários usados nas views.
- `safeproj/core/services.py` implementa regras de negócio reutilizáveis (por exemplo `ChallengeMatcher` e `StatusTransitionService`).
- `safeproj/core/views.py` define as views, que renderizam templates localizados em `safeproj/templates/`.
- Arquivos estáticos (CSS e JS) ficam em `safeproj/static/`.

A figura a seguir resume as principais relações (adaptar para o contexto da wiki se quiser incluir diagramas):

