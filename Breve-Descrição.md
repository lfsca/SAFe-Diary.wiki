O projeto é uma aplicação web construída em Django com o objetivo principal de auxiliar equipes a documentar desafios na adoção do SAFe (Scaled Agile Framework) e compartilhar soluções. O sistema permite cadastro e autenticação de usuários, registro de desafios e ocorrências, além de sugestões de soluções por colaboradores. Há ainda um mecanismo de correspondência textual (usando TF-IDF) para indicar o desafio mais próximo a partir da descrição do problema enviada pelo usuário.

Funcionalidades específicas:

Cadastro e login de usuários, incluindo registro de novos desafios e soluções (modelos SAFeChallenges, Solution, Ocurrence)

Busca de desafios compatíveis com um texto livre, por meio da classe ChallengeMatcher, que faz pré-processamento de texto e calcula similaridade entre os desafios existentes e a descrição fornecida pelo usuário

Interface de gestão para administradores aprovarem ou rejeitarem ocorrências e soluções, com filtros por tipo e status

Mapa interativo apresentando os principais papéis do SAFe, desenvolvido em JavaScript e integrado à página mapa.html

Público-alvo: o programa destina-se a profissionais e estudantes envolvidos com desenvolvimento ágil em escala, interessados em registrar e consultar desafios e práticas de adoção do SAFe em organizações.

Natureza do programa: trata-se de uma aplicação utilitária em desenvolvimento — servindo como uma prova de conceito de diário colaborativo sobre SAFe, incluindo demonstrações de filtragem, classificação manual e recursos de NLP para consulta.

Ressalvas de uso: o código é um projeto acadêmico/demonstrativo, sem garantia de estabilidade ou de proteção total contra falhas de segurança. Pode demandar configurações adicionais para uso em produção, especialmente no que se refere a banco de dados e autenticação.



