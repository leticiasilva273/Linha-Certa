# LINHA CERTA

## PROJETO DE SOFTWARE

## Stakeholders

| NOME                            | CARGO                         | E-MAIL                                                                              |
| ------------------------------- | ----------------------------- | ----------------------------------------------------------------------------------- |
| Thalita Cristina Chave Peronico | Desenvolvedora Front-end      | [t.peronico@estudante.ifro.edu.br](mailto:t.peronico@estudante.ifro.edu.br)         |
| Ana Clara Massary Funari        | Desenvolvedora Front-end      | [ana.massary@estudante.ifro.edu.br](mailto:ana.massary@estudante.ifro.edu.br)       |
| Ana Claudia Santos Moura        | Desenvolvedora Banco de Dados | [ana.moura@estudante.ifro.edu.br](mailto:ana.moura@estudante.ifro.edu.br)           |
| Leticia Silva Almeida           | Desenvolvedora Back-end       | [leticia.silva1@estudante.ifro.edu.br](mailto:leticia.silva1@estudante.ifro.edu.br) |
| Isabelly Lopes Bispo            | Desenvolvedora Back-end       | [lopes.i@estudante.ifro.edu.br](mailto:lopes.i@estudante.ifro.edu.br)               |

---

# Sumário

* RESUMO DO PROJETO
* INTRODUÇÃO
* PROPÓSITO DESTE DOCUMENTO
* DESCRIÇÃO GERAL
* USUÁRIOS DO SISTEMA
* ABRANGÊNCIA E SISTEMAS SIMILARES
* SUPOSIÇÕES E DEPENDÊNCIAS
* METODOLOGIA ADOTADA NO DESENVOLVIMENTO
* REQUISITOS DO SOFTWARE
* REQUISITOS FUNCIONAIS
* REQUISITOS NÃO FUNCIONAIS
* PROTOTIPAGEM
* DIAGRAMA DE CASOS DE USO
* DIAGRAMA DE CLASSES
* REFERÊNCIAS

---

# RESUMO DO PROJETO

| ITEM                       | DESCRIÇÃO                                                                                                                                                                                                                                |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NOME DO PROJETO            | Linha Certa                                                                                                                                                                                                                              |
| GERENTE DO PROJETO         | Roberto Guimarães                                                                                                                                                                                                                        |
| PRINCIPAL OBJETIVO         | Auxiliar estudantes e usuários do transporte público através de um aplicativo inteligente de rotas, horários e localização de ônibus.                                                                                                    |
| BENEFÍCIOS ESPERADOS       | * Melhor acessibilidade ao transporte público;<br>* Redução de atrasos escolares;<br>* Facilidade na localização de linhas e pontos;<br>* Melhor organização das rotas urbanas;<br>* Atualização colaborativa das informações de ônibus. |
| INÍCIO E TÉRMINO PREVISTOS | 14/05/2026 - 10/12/2026                                                                                                                                                                                                                  |

[ INÍCIO ]

---

# INTRODUÇÃO

## PROPÓSITO DESTE DOCUMENTO

Este documento destina-se aos clientes, engenheiros, gerentes e demais stakeholders deste projeto. O propósito deste documento é apresentar a descrição dos serviços e funções que o sistema Linha Certa deve prover, bem como as suas restrições de operação e propriedades gerais, a fim de ilustrar uma descrição detalhada do sistema para auxílio durante as etapas de análise, projeto e testes.

O documento especifica todos os requisitos funcionais e não funcionais do sistema e contém a prototipagem, além de diagramas UML que serão construídos levando-se em conta as funcionalidades identificadas durante a fase de concepção do sistema.

[ INÍCIO ]

---

# DESCRIÇÃO GERAL

## Usuários do Sistema

| USUÁRIO        | DESCRIÇÃO                                                                                                                                                |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Usuário Padrão | Realizam tarefas básicas como login, consulta de rotas, visualização de horários e busca por pontos de ônibus próximos.                                  |
| Administrador  | Responsáveis pelo gerenciamento das informações do sistema, cadastro de linhas, horários e validação das atualizações realizadas pelos usuários.         |
| Estudante      | Responsáveis pela utilização das funcionalidades do aplicativo para localizar ônibus, consultar horários, visualizar trajetos e salvar locais favoritos. |
| Colaborador    | Responsáveis por auxiliar na atualização colaborativa de horários, linhas e informações do transporte público.                                           |

[ INÍCIO ]

---

# Abrangência e Sistemas Similares

O Linha Certa possui características semelhantes a aplicativos de mobilidade urbana, porém com foco voltado à realidade estudantil e ao transporte público local.

O sistema busca oferecer uma experiência mais simples, intuitiva e acessível para estudantes que utilizam ônibus diariamente, principalmente em cidades menores onde aplicativos tradicionais possuem dados limitados.

Entre os diferenciais do sistema estão:

* Interface simplificada;
* Foco em estudantes;
* Atualização colaborativa de horários;
* Localização de pontos próximos;
* Priorização de locais acadêmicos;
* Melhor visualização de rotas e trajetos.

---

# Suposições e Dependências

* O sistema dependerá de acesso à internet para atualização das informações;
* O aplicativo utilizará geolocalização do dispositivo móvel;
* Algumas informações serão atualizadas pelos próprios usuários;
* O sistema poderá utilizar APIs de mapas e localização;
* Os usuários deverão permitir acesso à localização do aparelho.

[ INÍCIO ]

---

# Metodologia Adotada no Desenvolvimento

O projeto será desenvolvido utilizando metodologia ágil, visando entregas rápidas e validação contínua do MVP (Minimum Viable Product).

As etapas previstas incluem:

* Levantamento de requisitos;
* Desenvolvimento da prototipagem;
* Estruturação do banco de dados;
* Desenvolvimento do sistema Front-end e Back-end;
* Implementação das funcionalidades principais;
* Testes de usabilidade;
* Correções e melhorias contínuas.

[ INÍCIO ]

---

# Requisitos do Software

A especificação dos requisitos deste documento deve seguir as recomendações da norma IEEE Std-830-1998, levando em conta as recomendações do documento de características dos requisitos.

---

# Requisitos Funcionais

A tabela a seguir contém a relação dos Requisitos Funcionais elicitados, com as colunas: identificador, nome e descrição.

| IDENTIFICADOR | NOME                         | DESCRIÇÃO                                                                                                                                          |
| ------------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| RF-001        | Cadastrar Usuário            | Este requisito envolve a criação de um sistema que permita aos usuários realizarem cadastro no aplicativo através de informações pessoais básicas. |
| RF-002        | Realizar Login               | Este requisito diz respeito à autenticação dos usuários cadastrados no sistema.                                                                    |
| RF-003        | Consultar Rotas              | Este requisito envolve a apresentação das melhores rotas disponíveis entre origem e destino.                                                       |
| RF-004        | Visualizar Horários          | Este requisito permite que os usuários visualizem horários aproximados das linhas de ônibus.                                                       |
| RF-005        | Localizar Pontos Próximos    | Este requisito envolve a identificação de pontos de ônibus próximos à localização do usuário.                                                      |
| RF-006        | Exibir Caminho até o Destino | Este requisito permite visualizar o trajeto até o destino desejado.                                                                                |
| RF-007        | Salvar Locais Favoritos      | Este requisito permite salvar locais frequentemente utilizados, como IFRO, terminal e residência.                                                  |
| RF-008        | Atualizar Horários           | Este requisito envolve a colaboração dos usuários para informar horários reais dos ônibus.                                                         |
| RF-009        | Gerenciar Linhas             | Este requisito permite que administradores realizem cadastro, edição e exclusão de linhas de ônibus.                                               |
| RF-010        | Gerenciar Pontos de Ônibus   | Este requisito permite cadastrar e atualizar pontos de ônibus no sistema.                                                                          |
| RF-011        | Exibir Mapa Interativo       | Este requisito envolve a visualização das rotas e pontos através de mapas interativos.                                                             |
| RF-012        | Enviar Notificações          | Este requisito permite o envio de notificações sobre atrasos, alterações e avisos importantes.                                                     |
| RF-013        | Compartilhar Informações     | Este requisito permite compartilhar informações de linhas e horários entre usuários.                                                               |
| RF-014        | Validar Atualizações         | Este requisito permite que administradores validem informações enviadas pelos usuários.                                                            |
| RF-015        | Registrar Histórico          | Este requisito envolve o armazenamento do histórico de pesquisas e rotas realizadas pelo usuário.                                                  |

---

# Requisitos Não Funcionais

A tabela a seguir contém a relação dos Requisitos Não Funcionais identificados, contendo identificador, nome e descrição.

| IDENTIFICADOR | NOME            | DESCRIÇÃO                                                                                                         |
| ------------- | --------------- | ----------------------------------------------------------------------------------------------------------------- |
| RNF-001       | Usabilidade     | O sistema deve possuir interface simples, intuitiva e acessível para estudantes e usuários do transporte público. |
| RNF-002       | Desempenho      | O sistema deve apresentar tempo de resposta inferior a 5 segundos para consultas de rotas.                        |
| RNF-003       | Compatibilidade | O aplicativo deve funcionar em dispositivos Android e Web.                                                        |
| RNF-004       | Segurança       | Os dados dos usuários devem ser protegidos através de autenticação segura.                                        |
| RNF-005       | Disponibilidade | O sistema deve possuir disponibilidade mínima de 95%.                                                             |
| RNF-006       | Escalabilidade  | O sistema deve suportar crescimento gradual do número de usuários.                                                |

[ INÍCIO ]

---

# Prototipagem

Protótipo criado no FIGMA pelos estudantes responsáveis pelo projeto.

Imagem do Protótipo

[ INÍCIO ]

---

# Diagrama de Casos de Uso

Diagrama de Casos de Uso

[ INÍCIO ]

---

# Diagrama de Classes

Diagrama de Classes

[ INÍCIO ]

---

# REFERÊNCIAS

Esta subseção apresenta as referências aos documentos utilizados no auxílio à construção deste documento.

* UML
* Práticas para Especificação de Requisitos IEEE-830
* Conceitos de Mobilidade Urbana
* Desenvolvimento Mobile
* Sistemas de Geolocalização e Mapas
