# Documentação Técnica do Projeto SAFe Diary

Este documento apresenta informações essenciais do projeto **SAFe Diary**. Aqui você encontrará requisitos, visão geral da arquitetura, descrição funcional e detalhes sobre o código.

## 1. Requisitos Funcionais e Não Funcionais

### Funcionais
* [RF1] O sistema deve permitir que um internauta realize cadastro.
* [RF2] O sistema deve permitir que um usuário realize login.
* [RF3] O sistema deve exibir uma lista de desafios relacionados à metodologia SAFe.
* [RF4] O sistema deve possibilitar que o usuário visualize os detalhes de um desafio selecionado.
* [RF5] O sistema deve exibir as soluções cadastradas para cada desafio.
* [RF6] O sistema deve permitir que o usuário filtre ou selecione desafios.
* [RF7] O sistema deve permitir que um usuário registre ocorrências associadas a um desafio.
* [RF8] O sistema deve permitir que um usuário proponha novas soluções para um desafio.
* [RF9] O sistema deve permitir que um usuário proponha novos desafios.
* [RF10] O sistema deve identificar o desafio mais adequado a partir de uma descrição textual fornecida pelo usuário e apresentar as soluções cadastradas.
* [RF11] O sistema deve exibir, para cada desafio, as ocorrências registradas com usuário e data.
* [RF12] O sistema deve permitir que um administrador aprove ou rejeite ocorrências e soluções propostas.
* [RF13] O sistema deve restringir a área de gerenciamento apenas a administradores autenticados.
* [RF14] O sistema deve disponibilizar um mapa interativo das funções e eventos do SAFe.
* [RF15] O sistema deve permitir que o usuário encerre a sessão (logout).

### Não Funcionais
* [RNF1] A aplicação web deve ser desenvolvida em Python 3 e Django 5.
* [RNF2] O banco de dados padrão deve ser SQLite, podendo ser substituído por outro via configuração do Django.
* [RNF3] A interface deve utilizar Bootstrap 5.
* [RNF4] O código deve ser organizado para favorecer a manutenibilidade, seguindo princípios de design como divisão em services e forms.
* [RNF5] O sistema deve ser compatível com os principais navegadores modernos (Chrome, Firefox, Safari e Edge).

## 2. Visão Geral da Arquitetura

O projeto segue a estrutura típica de aplicativos Django:

- `safeproj/core/models.py` contém os modelos de domínio: `SAFeChallenges`, `Ocurrence` e `Solution`, além do enumerador `StatusChoices`.
- `safeproj/core/forms.py` centraliza os formulários usados nas views.
- `safeproj/core/services.py` implementa regras de negócio reutilizáveis (por exemplo `ChallengeMatcher` e `StatusTransitionService`).
- `safeproj/core/views.py` define as views, que renderizam templates localizados em `safeproj/templates/`.
- Arquivos estáticos (CSS e JS) ficam em `safeproj/static/`.

