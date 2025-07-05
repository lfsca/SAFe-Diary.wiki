# Documentação Técnica do Projeto SAFe Diary

Este documento apresenta informações essenciais do projeto **SAFe Diary**. Aqui você encontrará requisitos e visão geral da arquitetura.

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

## 2. Modelagem

![image](https://github.com/user-attachments/assets/a2fe5ca2-7d95-40b9-a447-b6665f1a0fe5)

A entidade SAFeChallenges representa os desafios em si. Cada desafio possui um título (title), uma descrição detalhada (description) e uma data de criação (created_in).

A entidade Solution armazena as soluções propostas para os desafios. Cada solução está associada a um desafio (challenge) e a um autor (author), que é um usuário cadastrado no sistema. A solução inclui uma descrição (description), a data de criação (created_at) e um campo de status (status) que indica se a solução está pendente, aprovada ou rejeitada.

A entidade Ocurrence representa registros reais de quando e onde um desafio foi observado. Assim como a solução, ela está vinculada a um desafio (challenge) e a um usuário (user) que registrou a ocorrência. Os campos adicionais incluem a data da ocorrência (occurred_at), uma descrição opcional (notes) e um campo de status que segue a mesma lógica das soluções.

A entidade SolutionEvaluation permite que usuários avaliem as soluções propostas. Cada avaliação está vinculada a uma solução (solution) e a um usuário (user) que realizou a avaliação. Os campos incluem uma nota (rating), uma explicação opcional (explanation) e a data de criação da avaliação (created_at). Existe uma restrição de unicidade que impede que um mesmo usuário avalie mais de uma vez a mesma solução.

Por fim, a entidade User (padrão do Django) representa os usuários do sistema. Esses usuários podem tanto propor soluções quanto registrar ocorrências e avaliar soluções. A tabela de usuários inclui informações como nome de usuário, e-mail, permissões administrativas, entre outros.

Os relacionamentos principais são:

* Um desafio (SAFeChallenge) pode ter várias soluções (Solution) e várias ocorrências (Ocurrence);

* Cada solução e cada ocorrência está associada a um único desafio;

* Cada solução e cada ocorrência está associada a um único usuário;

* Uma solução pode receber várias avaliações (SolutionEvaluation);

* Cada avaliação está vinculada a uma única solução e a um único usuário (um usuário só pode avaliar uma mesma solução uma vez).

## 3. Testes do Sistema

Os testes foram desenvolvidos com o framework de testes do Django (TestCase), cobrindo os principais fluxos da aplicação, como registro de usuários, criação de desafios, submissão de soluções, registro de ocorrências e avaliações.

Tipos de testes realizados:
* Formulários: Verificam a validade dos dados, como senhas que não coincidem no cadastro.

* Serviços: Testes da lógica de negócio, como mudança de status de uma ocorrência.

* Views (páginas): Simulação de requisições GET e POST para verificar se as páginas funcionam corretamente e com as permissões adequadas.

Exemplos:
* Apenas administradores acessam a criação de desafios.

* Soluções só podem ser avaliadas se estiverem com status accepted.

* Testes garantem que redirecionamentos, mensagens e persistência estejam corretos.

* Dependências externas como o ChallengeMatcher foram testadas com uso de mocks.

## 4. Visão Geral da Arquitetura

O projeto segue a estrutura típica de aplicativos Django:

- `safeproj/core/models.py` contém os modelos de domínio: `SAFeChallenges`, `Ocurrence` e `Solution`, além do enumerador `StatusChoices`.
- `safeproj/core/forms.py` centraliza os formulários usados nas views.
- `safeproj/core/services.py` implementa regras de negócio reutilizáveis (por exemplo `ChallengeMatcher` e `StatusTransitionService`).
- `safeproj/core/views.py` define as views, que renderizam templates localizados em `safeproj/templates/`.
- `safeproj/core/tests.py` contém os testes automatizados do sistema, utilizando TestCase. Cobre validações de formulários, lógica de serviços, e o comportamento das views por meio de simulações com o cliente de testes (Client).
- `safeproj/core/urls.py` mapeia as URLs para as views correspondentes. É o ponto de entrada das rotas específicas da aplicação core.
- `safeproj/urls.py` arquivo de roteamento principal do projeto Django. Inclui as rotas globais e conecta as URLs dos apps individuais (como core).
- `safeproj/settings.py` define as configurações globais do projeto, como apps instalados, banco de dados, diretórios estáticos, configuração de templates, autenticação e internacionalização.
- `safeproj/templates/` diretório que armazena os arquivos HTML utilizados pelas views. Os templates são organizados para refletir as páginas do sistema, como home.html, challenges.html, register.html, etc.
- `safeproj/core/views.py` define as views da aplicação, responsáveis por controlar o fluxo entre os dados (models), regras de negócio (services), formulários e templates.

