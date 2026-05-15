# LINHA CERTA

# PROJETO DE SOFTWARE

## Stakeholders

| NOME                            | CARGO                         | RESPONSABILIDADE                                         |
| ------------------------------- | ----------------------------- | -------------------------------------------------------- |
| Roberto Guimarães               | Gerente do Projeto            | Orientação e acompanhamento do projeto                   |
| Thalita Cristina Chave Peronico | Desenvolvedora Front-end      | Desenvolvimento das telas e interface                    |
| Ana Clara Massary Funari        | Desenvolvedora Front-end      | Desenvolvimento visual e prototipagem                    |
| Ana Claudia Santos Moura        | Desenvolvedora Banco de Dados | Criação e organização do banco de dados MySQL            |
| Leticia Silva Almeida           | Desenvolvedora Back-end       | Desenvolvimento da parte lógica do sistema               |
| Isabelly Lopes Bispo            | Desenvolvedora Back-end       | Desenvolvimento da conexão com o banco e funcionalidades |

---

# SUMÁRIO

1. Resumo do Projeto
2. Introdução
3. Propósito do Documento
4. Descrição Geral
5. Objetivos do Sistema
6. Justificativa
7. Usuários do Sistema
8. Abrangência e Sistemas Similares
9. Suposições e Dependências
10. Metodologia de Desenvolvimento
11. Levantamento de Requisitos
12. Requisitos Funcionais
13. Requisitos Não Funcionais
14. Regras de Negócio
15. Modelagem do Banco de Dados
16. Modelo Conceitual
17. Modelo Lógico
18. Arquitetura Simplificada do Sistema
19. Estrutura em Camadas
20. Tecnologias Utilizadas
21. Prototipagem
22. MVP do Sistema
23. Coleta Automática de Dados
24. Backup e Histórico
25. Testes do Sistema
26. Publicação do Sistema
27. Manutenção
28. Considerações Finais
29. Referências

---

# 1. RESUMO DO PROJETO

| ITEM               | DESCRIÇÃO                                                                                              |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| Nome do Projeto    | Linha Certa                                                                                            |
| Tipo de Sistema    | Sistema Web                                                                                            |
| Objetivo Principal | Auxiliar estudantes e usuários do transporte público na consulta de linhas, horários e rotas de ônibus |
| Público-alvo       | Estudantes, usuários do transporte público e administradores do sistema                                |
| Banco de Dados     | MySQL                                                                                                  |
| Início Previsto    | 14/05/2026                                                                                             |
| Término Previsto   | 10/12/2026                                                                                             |

O Linha Certa é um sistema desenvolvido para facilitar o acesso às informações do transporte público, como horários, linhas, pontos de ônibus e rotas. O projeto busca tornar essas informações mais organizadas, acessíveis e atualizadas.

---

# 2. INTRODUÇÃO

O transporte público é utilizado diariamente por estudantes e trabalhadores. Porém, muitas vezes as informações sobre horários, linhas e trajetos não são claras, estão desatualizadas ou são difíceis de encontrar.

Pensando nisso, o projeto Linha Certa tem como objetivo criar um sistema simples e funcional, onde o usuário possa consultar informações do transporte público de forma rápida e prática.

O sistema também poderá utilizar informações já existentes no site da empresa responsável pelo transporte, com o objetivo de manter os dados atualizados e organizados em um banco de dados próprio.

---

# 3. PROPÓSITO DO DOCUMENTO

Este documento tem como objetivo apresentar a organização do projeto Linha Certa, explicando suas funcionalidades, requisitos, banco de dados, tecnologias utilizadas e etapas de desenvolvimento.

Ele servirá como guia para a equipe durante o desenvolvimento do sistema, ajudando na organização das tarefas e na definição do que deve ser feito.

---

# 4. DESCRIÇÃO GERAL

O Linha Certa será um sistema web que permitirá ao usuário consultar informações relacionadas ao transporte público.

O sistema poderá conter:

* Consulta de linhas de ônibus;
* Consulta de horários;
* Visualização de rotas;
* Localização de pontos de ônibus;
* Painel administrativo;
* Cadastro e edição de informações;
* Backup dos dados;
* Histórico de alterações;
* Atualização das informações com base no site da empresa de transporte.

---

# 5. OBJETIVOS DO SISTEMA

## Objetivo Geral

Desenvolver um sistema web para consulta e organização de informações do transporte público urbano.

## Objetivos Específicos

* Facilitar a consulta de horários de ônibus;
* Permitir a visualização de linhas e rotas;
* Organizar os dados em um banco MySQL;
* Criar uma interface simples para os usuários;
* Criar um painel administrativo para gerenciar as informações;
* Manter um histórico de alterações;
* Realizar backup das informações cadastradas;
* Possibilitar a atualização dos dados com base em informações externas.

---

# 6. JUSTIFICATIVA

O projeto se justifica pela necessidade de melhorar o acesso às informações do transporte público. Muitos usuários dependem dessas informações para chegar à escola, ao trabalho ou a outros compromissos.

Com o Linha Certa, essas informações ficarão mais organizadas, acessíveis e fáceis de consultar.

Além disso, o projeto contribui para o aprendizado da equipe, pois envolve conhecimentos de desenvolvimento web, banco de dados MySQL, levantamento de requisitos, prototipagem, programação e testes.

---

# 7. USUÁRIOS DO SISTEMA

| USUÁRIO        | DESCRIÇÃO                                                                                   |
| -------------- | ------------------------------------------------------------------------------------------- |
| Usuário Padrão | Pessoa que acessa o sistema para consultar linhas, horários e rotas                         |
| Estudante      | Usuário que utiliza o transporte público para ir à escola, faculdade ou curso               |
| Administrador  | Pessoa responsável por cadastrar, editar e excluir informações no sistema                   |
| Colaborador    | Pessoa que pode auxiliar na atualização das informações, caso essa função seja implementada |

---

# 8. ABRANGÊNCIA E SISTEMAS SIMILARES

O Linha Certa possui características semelhantes a aplicativos de mobilidade urbana, porém com foco no transporte público local.

Diferenciais do sistema:

* Interface mais simples;
* Foco na realidade da cidade;
* Informações organizadas em um banco próprio;
* Possibilidade de atualização automática;
* Painel administrativo;
* Histórico e backup dos dados.

---

# 9. SUPOSIÇÕES E DEPENDÊNCIAS

* O sistema dependerá de acesso à internet;
* O banco de dados utilizado será MySQL;
* O sistema poderá depender do site da empresa de transporte para obter informações;
* O usuário precisará acessar o sistema por navegador ou dispositivo móvel;
* O painel administrativo será acessado apenas por usuários autorizados;
* Algumas funcionalidades poderão depender de APIs de mapas ou localização.

---

# 10. METODOLOGIA DE DESENVOLVIMENTO

O projeto será desenvolvido de forma organizada, em etapas.

A equipe poderá utilizar uma metodologia ágil simples, dividindo o projeto em pequenas entregas.

## Etapas principais

1. Levantamento de requisitos;
2. Prototipagem das telas;
3. Criação do banco de dados;
4. Desenvolvimento do front-end;
5. Desenvolvimento do back-end;
6. Conexão com o banco MySQL;
7. Implementação das funcionalidades principais;
8. Testes;
9. Correções;
10. Publicação do sistema.

---

# 11. LEVANTAMENTO DE REQUISITOS

O levantamento de requisitos é a etapa em que a equipe define tudo que o sistema precisa ter.

Nessa etapa, são levantadas as funcionalidades, os usuários, as regras do sistema e as necessidades do projeto.

## Perguntas importantes

* Quem irá usar o sistema?
* Quais informações o sistema deve mostrar?
* Quem poderá cadastrar e alterar dados?
* O sistema terá login?
* Quais dados precisam ser salvos no banco?
* O sistema precisará buscar informações de outro site?

---

# 12. REQUISITOS FUNCIONAIS

Requisitos funcionais são as funções que o sistema deve realizar.

| ID     | REQUISITO            | DESCRIÇÃO                                                      |
| ------ | -------------------- | -------------------------------------------------------------- |
| RF-001 | Cadastrar Usuário    | Permitir que usuários sejam cadastrados no sistema             |
| RF-002 | Realizar Login       | Permitir que usuários acessem o sistema com e-mail e senha     |
| RF-003 | Consultar Linhas     | Permitir a visualização das linhas de ônibus cadastradas       |
| RF-004 | Consultar Horários   | Permitir que o usuário veja os horários das linhas             |
| RF-005 | Consultar Rotas      | Permitir visualizar o trajeto das linhas                       |
| RF-006 | Localizar Pontos     | Permitir visualizar pontos de ônibus cadastrados               |
| RF-007 | Gerenciar Linhas     | Permitir que o administrador cadastre, edite e exclua linhas   |
| RF-008 | Gerenciar Horários   | Permitir que o administrador cadastre, edite e exclua horários |
| RF-009 | Gerenciar Pontos     | Permitir que o administrador cadastre pontos de ônibus         |
| RF-010 | Registrar Alterações | Salvar histórico de alterações feitas no sistema               |
| RF-011 | Fazer Backup         | Permitir guardar cópias dos dados do sistema                   |
| RF-012 | Atualizar Dados      | Permitir atualização manual ou automática das informações      |

---

# 13. REQUISITOS NÃO FUNCIONAIS

Requisitos não funcionais são características de qualidade do sistema.

| ID      | REQUISITO       | DESCRIÇÃO                                                   |
| ------- | --------------- | ----------------------------------------------------------- |
| RNF-001 | Usabilidade     | O sistema deve ser fácil de usar                            |
| RNF-002 | Responsividade  | O sistema deve funcionar em computador e celular            |
| RNF-003 | Segurança       | O sistema deve proteger dados de usuários e administradores |
| RNF-004 | Desempenho      | As consultas devem carregar em poucos segundos              |
| RNF-005 | Disponibilidade | O sistema deve estar disponível sempre que possível         |
| RNF-006 | Organização     | O código e o banco devem ser bem organizados                |
| RNF-007 | Manutenção      | O sistema deve permitir correções e melhorias futuras       |

---

# 14. REGRAS DE NEGÓCIO

Regras de negócio são condições que o sistema deve seguir.

| ID     | REGRA                                                                                         |
| ------ | --------------------------------------------------------------------------------------------- |
| RN-001 | Apenas administradores podem cadastrar, editar ou excluir linhas                              |
| RN-002 | Apenas administradores podem alterar horários oficiais                                        |
| RN-003 | Toda alteração importante deve ser registrada no histórico                                    |
| RN-004 | O sistema deve manter backup dos dados                                                        |
| RN-005 | Usuários comuns podem apenas consultar informações                                            |
| RN-006 | Informações coletadas de outro site devem ser conferidas antes de substituir dados existentes |

---

# 15. MODELAGEM DO BANCO DE DADOS

A modelagem do banco de dados define como as informações serão armazenadas.

Como a equipe está aprendendo MySQL, o banco escolhido será o MySQL, utilizando SQL direto.

Neste projeto, não será necessário utilizar ORM. O sistema poderá se conectar diretamente ao banco usando comandos SQL como:

* SELECT;
* INSERT;
* UPDATE;
* DELETE.

---

# 16. MODELO CONCEITUAL

O modelo conceitual mostra as principais entidades do sistema.

## Entidades principais

* Usuário;
* Linha;
* Horário;
* Rota;
* Ponto de Ônibus;
* Administrador;
* Log de Alteração;
* Backup.

## Relacionamentos principais

* Uma linha pode ter vários horários;
* Uma linha pode ter vários pontos;
* Um usuário pode consultar várias linhas;
* Um administrador pode cadastrar várias informações;
* Uma alteração gera um registro no histórico.

---

# 17. MODELO LÓGICO

O modelo lógico representa as tabelas que serão criadas no MySQL.

## Tabela: usuarios

| CAMPO        | TIPO         | DESCRIÇÃO                               |
| ------------ | ------------ | --------------------------------------- |
| id_usuario   | INT          | Identificador do usuário                |
| nome         | VARCHAR(100) | Nome do usuário                         |
| email        | VARCHAR(100) | E-mail do usuário                       |
| senha        | VARCHAR(255) | Senha do usuário                        |
| tipo_usuario | VARCHAR(30)  | Tipo do usuário: comum ou administrador |

## Tabela: linhas

| CAMPO        | TIPO         | DESCRIÇÃO              |
| ------------ | ------------ | ---------------------- |
| id_linha     | INT          | Identificador da linha |
| nome_linha   | VARCHAR(100) | Nome da linha          |
| numero_linha | VARCHAR(20)  | Número da linha        |
| descricao    | TEXT         | Descrição da linha     |

## Tabela: horarios

| CAMPO      | TIPO        | DESCRIÇÃO                  |
| ---------- | ----------- | -------------------------- |
| id_horario | INT         | Identificador do horário   |
| id_linha   | INT         | Chave estrangeira da linha |
| horario    | TIME        | Horário do ônibus          |
| dia_semana | VARCHAR(30) | Dia da semana              |

## Tabela: pontos

| CAMPO      | TIPO         | DESCRIÇÃO               |
| ---------- | ------------ | ----------------------- |
| id_ponto   | INT          | Identificador do ponto  |
| nome_ponto | VARCHAR(100) | Nome do ponto de ônibus |
| endereco   | VARCHAR(150) | Endereço do ponto       |
| referencia | VARCHAR(150) | Referência do local     |

## Tabela: logs

| CAMPO               | TIPO         | DESCRIÇÃO                     |
| ------------------- | ------------ | ----------------------------- |
| id_log              | INT          | Identificador do log          |
| acao                | VARCHAR(100) | Ação realizada                |
| data_acao           | DATETIME     | Data da ação                  |
| usuario_responsavel | VARCHAR(100) | Usuário responsável pela ação |

## Tabela: backups

| CAMPO       | TIPO     | DESCRIÇÃO                     |
| ----------- | -------- | ----------------------------- |
| id_backup   | INT      | Identificador do backup       |
| data_backup | DATETIME | Data do backup                |
| descricao   | TEXT     | Descrição do backup realizado |

---

# 18. ARQUITETURA SIMPLIFICADA DO SISTEMA

A arquitetura do sistema será simples e adequada ao nível de aprendizado da equipe.

```text
Usuário
↓
Tela do Sistema
↓
Back-end
↓
Banco de Dados MySQL
```

Também poderá existir um robô separado para buscar informações no site da empresa:

```text
Site da Empresa
↓
Robô de Coleta
↓
Banco de Dados MySQL
↓
Sistema Linha Certa
```

---

# 19. ESTRUTURA EM CAMADAS

Mesmo sendo um sistema simples, ele pode ser organizado em camadas.

## Camada de Interface

É a parte visual do sistema, onde o usuário clica, consulta informações e navega pelas telas.

Exemplos:

* Página inicial;
* Tela de horários;
* Tela de linhas;
* Tela de login;
* Painel administrativo.

## Camada de Lógica

É a parte que processa as informações.

Exemplos:

* Verificar login;
* Buscar linhas no banco;
* Cadastrar horário;
* Atualizar informações.

## Camada de Banco de Dados

É onde as informações ficam armazenadas.

Exemplo:

* Usuários;
* Linhas;
* Horários;
* Pontos;
* Logs.

## Camada de Coleta de Dados

É a parte responsável por buscar informações em outro site, caso seja necessário.

Exemplo:

* Acessar o site da empresa;
* Ler os horários disponíveis;
* Comparar com os dados salvos;
* Atualizar o banco.

---

# 20. TECNOLOGIAS UTILIZADAS

| TECNOLOGIA | FINALIDADE                                |
| ---------- | ----------------------------------------- |
| HTML       | Estrutura das páginas                     |
| CSS        | Estilização das páginas                   |
| JavaScript | Interatividade do sistema                 |
| Node.js    | Desenvolvimento do back-end               |
| Express    | Criação das rotas do back-end             |
| MySQL      | Banco de dados                            |
| SQL        | Consultas ao banco de dados               |
| Python     | Coleta automática de dados, se necessário |
| GitHub     | Versionamento do projeto                  |
| Figma      | Prototipagem das telas                    |

## Observação sobre ORM

ORM é uma ferramenta que facilita a comunicação entre o sistema e o banco de dados. Porém, como a equipe ainda está aprendendo MySQL, o projeto será desenvolvido inicialmente com SQL direto.

Dessa forma, a equipe conseguirá entender melhor como o banco funciona, praticando comandos como SELECT, INSERT, UPDATE e DELETE.

---

# 21. PROTOTIPAGEM

A prototipagem será feita antes do desenvolvimento das telas.

O protótipo ajuda a equipe a visualizar como o sistema ficará e evita retrabalho durante a programação.

## Telas previstas

* Tela inicial;
* Tela de login;
* Tela de cadastro;
* Tela de consulta de linhas;
* Tela de consulta de horários;
* Tela de rotas;
* Tela de pontos de ônibus;
* Painel administrativo.

---

# 22. MVP DO SISTEMA

MVP significa Produto Mínimo Viável.

É a primeira versão funcional do sistema, contendo apenas o que é mais importante.

## MVP do Linha Certa

* Tela inicial;
* Consulta de linhas;
* Consulta de horários;
* Cadastro de linhas pelo administrador;
* Cadastro de horários pelo administrador;
* Banco de dados MySQL funcionando;
* Login de administrador.

Depois que o MVP estiver funcionando, novas funções poderão ser adicionadas.

---

# 23. COLETA AUTOMÁTICA DE DADOS

O sistema poderá ter uma função para buscar informações no site da empresa de transporte.

Essa função pode ser feita com Python.

## Funcionamento simples

1. O robô acessa o site da empresa;
2. O robô lê as informações de linhas e horários;
3. O sistema compara com os dados já salvos;
4. Se houver mudança, o banco de dados é atualizado;
5. A alteração fica registrada no histórico.

## Fluxo

```text
Site da Empresa
↓
Python
↓
MySQL
↓
Sistema Linha Certa
```

---

# 24. BACKUP E HISTÓRICO

O backup serve para guardar uma cópia dos dados do sistema.

O histórico serve para registrar as alterações feitas.

## Exemplo

Se um horário for alterado, o sistema pode salvar:

* Horário antigo;
* Horário novo;
* Data da alteração;
* Usuário responsável.

Isso ajuda a manter maior controle e segurança sobre os dados.

---

# 25. TESTES DO SISTEMA

Antes da entrega final, o sistema deverá ser testado.

## Testes previstos

* Testar se o login funciona;
* Testar se as linhas aparecem corretamente;
* Testar se os horários são cadastrados corretamente;
* Testar se o sistema funciona no celular;
* Testar se os dados estão sendo salvos no MySQL;
* Testar se o administrador consegue editar informações;
* Testar se usuários comuns não conseguem acessar funções administrativas.

---

# 26. PUBLICAÇÃO DO SISTEMA

Após o desenvolvimento e os testes, o sistema poderá ser publicado para acesso online.

## Opções de publicação

* Front-end em hospedagem web;
* Back-end em servidor;
* Banco MySQL em servidor ou serviço online.

Caso o projeto seja apenas acadêmico, ele também pode ser apresentado localmente usando o computador da equipe.

---

# 27. MANUTENÇÃO

Após a entrega, o sistema poderá receber melhorias e correções.

## Possíveis melhorias futuras

* Mapa interativo;
* Notificações de alterações;
* Aplicativo mobile;
* Localização em tempo real;
* Melhorias no painel administrativo;
* Atualização automática mais completa;
* Relatórios de uso.

---

# 28. CONSIDERAÇÕES FINAIS

O projeto Linha Certa tem como objetivo desenvolver um sistema simples, funcional e útil para consulta de informações do transporte público.

A escolha do MySQL é adequada ao projeto, pois é uma tecnologia estudada pela equipe e permite armazenar os dados de forma organizada.

O desenvolvimento sem ORM torna o projeto mais simples e facilita o aprendizado dos comandos SQL e da lógica de banco de dados.

Com uma boa organização, prototipagem, levantamento de requisitos e testes, o sistema poderá atender às necessidades dos usuários e servir como um projeto acadêmico completo.

---

# 29. REFERÊNCIAS

* Conceitos de Engenharia de Software;
* Levantamento de Requisitos;
* Modelagem de Banco de Dados;
* MySQL;
* SQL;
* Desenvolvimento Web;
* HTML, CSS e JavaScript;
* Node.js;
* Prototipagem com Figma;
* UML.
