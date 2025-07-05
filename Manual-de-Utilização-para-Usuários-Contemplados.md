## **1. Instalação e Execução da Aplicação**

Instale as dependências:
pip install -r requirements.txt

Colete arquivos estáticos:
python manage.py collectstatic

Inicie o servidor:
python manage.py runserver

## Possíveis Problemas

Se faltar alguma dependência, verifique se está usando o ambiente virtual correto.

## **2. Criar Conta**

* Abra a sidebar

* Acesse register.

* Preencha nome de usuário, e‑mail, senha e confirmação de senha.

* Clique em Register.

* Campos e validações estão definidos em RegisterForm. Se as senhas não coincidirem, o sistema exibirá a mensagem “As senhas não coincidem”.

## **3. Fazer Login**

* Abra a sidebar

* Acesse login.

* Informe usuário e senha.

* Clique em Entrar.

* A página mostra mensagens de erro em caso de credenciais inválidas.

## **4. Navegação Principal**
* Pelo menu lateral (template base.html) é possível acessar:

* Home (/)

* Challenges

* Describe Your Problem (/search)

* Map

* Logout

* Usuários administradores autenticados veem links adicionais e administradores ganham acesso à área Manage e Add Challenge.

## **5. Registrar um Challenge (Administrador)**
* Acesse Add Challenge.

* Escreva o nome do desafio e descreva em detalhes.

* Envie o formulário para salvar.

## **6. Visualizar Challenges**
* Visite Challenges.

* Selecione um desafio na lista central.

* Veja descrições e soluções aprovadas; do lado direito aparecem ocorrências relacionadas.

* O JavaScript challenges.js atualiza a página conforme a seleção.

## **7. Registrar Ocorrência**
* Na página de desafios, selecione um desafio.

* Clique em Registrar Ocorrência.

* Informe a data e notas (opcional) e salve.

* Formulário definido em OcurrenceForm.

## **8. Sugerir Solução**
* Na página de desafios, selecione um desafio.

* Clique em Suggest Solution.

* Escreva a solução e envie.

## **9. Descrever Problema (Busca por NLP)**
* Acesse /search.

* Digite a descrição do problema.

* Clique em Get Solutions To Your Problem.

* A aplicação mostrará o desafio mais compatível e suas soluções cadastradas.

* A lógica de correspondência está em ChallengeMatcher. Se nenhum texto for enviado, nada será exibido.

## **10. Mapa Interativo**
* Abra /mapa.

* Passe o cursor sobre as áreas do canvas para ver dicas.

* Clique em uma área para abrir o modal com informações.

* O comportamento está definido em mapa.js.

## **11. Gerenciar Ocorrências e Soluções (Administrador)**
* Acesse /manage. Usuários não administradores serão redirecionados para o login se tentarem acessar.

* Escolha o tipo (Solution ou Occurrence), o desafio e o status para filtrar.

* Clique em um item para ver detalhes.

* Utilize os botões Accept, Reject ou Mark Pending para alterar o status.

* A interface está em manage.html.

* Possíveis Problemas

* Filtros incompletos impedem a listagem de itens. Se nenhum resultado aparecer, verifique se todos os campos estão preenchidos.

## **12. Avaliar Solução**

* Na página de desafios, selecione um desafio que possua soluções aprovadas.

* Abaixo de cada solução, clique em “Avaliar” (visível apenas se a solução estiver com status accepted).

* Preencha a nota (1 a 5) e uma explicação opcional.

* Envie o formulário.

## **13. Logout**
* Selecione “Logout” no menu lateral para encerrar a sessão. Você retornará à página de login.