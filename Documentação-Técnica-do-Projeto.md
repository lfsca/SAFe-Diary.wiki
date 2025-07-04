<html>
<body>
<!--StartFragment-->
# Guia de Reutilização do SAFe Diary
--
2 | +
+3 | +Este documento apresenta informações essenciais para equipes que desejam reaproveitar o projeto **SAFe Diary**, seja total ou parcialmente. Aqui você encontrará requisitos, visão geral da arquitetura, descrição funcional e detalhes sobre o código.
4 | +
5 | +## 1. Requisitos Funcionais e Não Funcionais
6 | +
7 | +### Funcionais
8 | +- Cadastro de usuários e autenticação.
9 | +- Registro de desafios relacionados à adoção do SAFe (Scaled Agile Framework).
10 | +- Registro de ocorrências associadas a cada desafio.
11 | +- Proposição de soluções para os desafios registrados.
12 | +- Pesquisa de desafios por meio de descrição em linguagem natural.
13 | +- Área administrativa para aceitar ou rejeitar ocorrências e soluções.
14 | +
15 | +### Não Funcionais
16 | +- Aplicação web desenvolvida em **Python 3** e **Django 5**.
17 | +- Banco de dados padrão SQLite (pode ser substituído por outro via configuração do Django).
18 | +- Interface baseada em **Bootstrap 5**.
19 | +- Código organizado para favorecer manutenibilidade e seguir princípios de design (ex.: divisão em *services* e *forms*).
20 | +
21 | +## 2. Visão Geral da Arquitetura
22 | +
23 | +O projeto segue a estrutura típica de aplicativos Django:
24 | +
25 | +- `safeproj/core/models.py` contém os modelos de domínio: `SAFeChallenges`, `Ocurrence` e `Solution`, além do enumerador `StatusChoices`.
26 | +- `safeproj/core/forms.py` centraliza os formulários usados nas views.
27 | +- `safeproj/core/services.py` implementa regras de negócio reutilizáveis (por exemplo `ChallengeMatcher` e `StatusTransitionService`).
28 | +- `safeproj/core/views.py` define as views, que renderizam templates localizados em `safeproj/templates/`.
29 | +- Arquivos estáticos (CSS e JS) ficam em `safeproj/static/`.
30 | +
31 | +A figura a seguir resume as principais relações (adaptar para o contexto da wiki se quiser incluir diagramas):
32 | +
33 | +```
34 | +Usuário ----> Ocurrence ----> SAFeChallenges <---- Solution <---- Usuário
35 | +```
36 | +
37 | +## 3. Descrição Funcional do Software
38 | +
39 | +1. **Cadastro e Login**: Usuários podem criar conta e autenticar-se. Após o login, podem registrar ocorrências e propor soluções.
40 | +2. **Registro de Desafios**: É possível cadastrar novos desafios do SAFe informando título e descrição.
41 | +3. **Registro de Ocorrências**: Para cada desafio, o usuário registra quando a situação ocorreu e notas opcionais.
42 | +4. **Proposição de Soluções**: Qualquer usuário autenticado pode sugerir uma solução para um desafio específico.
43 | +5. **Busca por Descrição**: A tela "Describe Your Problem" recebe uma descrição em texto livre e utiliza o `ChallengeMatcher` para identificar o desafio mais próximo, listando as soluções cadastradas.
44 | +6. **Gestão Administrativa**: Usuários com perfil administrativo podem aprovar ou rejeitar ocorrências e soluções através da página "Manage".
45 | +
46 | +## 4. Sobre o Código
47 | +
48 | +- **Linguagem**: Python 3.
49 | +- **Framework**: Django 5.0.8 conforme `requirements.txt`.
50 | +- **Dependências**: listadas em `requirements.txt`; incluem `django-browser-reload` para desenvolvimento e bibliotecas de NLP (`sklearn`, `nltk`).
51 | +- **Estrutura de Comentários**: o código utiliza comentários sucintos para explicar trechos importantes, especialmente nos serviços e formulários.
52 | +- **Diretivas de Execução**: o arquivo `manage.py` serve como ponto de entrada para comandos Django (`runserver`, `migrate`, etc.). Utilize `python manage.py` seguido do comando desejado.
53 | +- **Configuração**: variáveis sensíveis podem ser definidas em `.env` (exemplo em `.env.example`). Ajuste `DEBUG`, `ALLOWED_HOSTS` e credenciais de banco conforme necessário.
54 | +
55 | +Este guia resume as principais informações para reutilizar o projeto. Consulte o código e o arquivo `README.md` para instruções de instalação e execução.
56 | +

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>