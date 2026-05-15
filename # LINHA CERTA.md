# LINHA CERTA

# DOCUMENTAÇÃO TÉCNICA DO PROJETO

## Stakeholders

| NOME | CARGO | RESPONSABILIDADE |
|---|---|---|
| Roberto Guimarães | Gerente do Projeto | Gerenciamento geral do projeto |
| Thalita Cristina Chave Peronico | Desenvolvedora Front-end | Desenvolvimento da interface do sistema |
| Ana Clara Massary Funari | Desenvolvedora Front-end | Desenvolvimento da interface e experiência do usuário |
| Ana Claudia Santos Moura | Desenvolvedora Banco de Dados | Modelagem e estruturação do banco de dados |
| Leticia Silva Almeida | Desenvolvedora Back-end | Desenvolvimento da API, regras de negócio e integrações |
| Isabelly Lopes Bispo | Desenvolvedora Back-end | Desenvolvimento da API e autenticação |

---

# SUMÁRIO

1. RESUMO DO PROJETO
2. INTRODUÇÃO
3. PROPÓSITO DO DOCUMENTO
4. DESCRIÇÃO GERAL
5. OBJETIVOS DO SISTEMA
6. JUSTIFICATIVA
7. USUÁRIOS DO SISTEMA
8. ABRANGÊNCIA E SISTEMAS SIMILARES
9. SUPOSIÇÕES E DEPENDÊNCIAS
10. METODOLOGIA DE DESENVOLVIMENTO
11. LEVANTAMENTO DE REQUISITOS
12. REQUISITOS FUNCIONAIS
13. REQUISITOS NÃO FUNCIONAIS
14. REGRAS DE NEGÓCIO
15. MODELAGEM DO SISTEMA
16. MODELAGEM CONCEITUAL
17. MODELAGEM LÓGICA
18. ARQUITETURA DO SISTEMA
19. ESTRUTURAMENTO EM CAMADAS
20. TECNOLOGIAS UTILIZADAS
21. PROTOTIPAGEM
22. DIAGRAMA DE CASOS DE USO
23. DIAGRAMA DE CLASSES
24. MVP DO SISTEMA
25. WEB SCRAPING E AUTOMAÇÃO
26. BACKUP E VERSIONAMENTO
27. TESTES DO SISTEMA
28. DEPLOY E HOSPEDAGEM
29. MONITORAMENTO E MANUTENÇÃO
30. CONSIDERAÇÕES FINAIS
31. REFERÊNCIAS

---

# 1. RESUMO DO PROJETO

| ITEM | DESCRIÇÃO |
|---|---|
| NOME DO PROJETO | Linha Certa |
| OBJETIVO PRINCIPAL | Desenvolver uma plataforma inteligente de transporte público para consulta de rotas, horários, linhas e pontos de ônibus urbanos. |
| TIPO DE SISTEMA | Sistema Web Responsivo |
| PÚBLICO-ALVO | Estudantes, usuários do transporte público e administradores urbanos |
| PRINCIPAIS FUNCIONALIDADES | Consulta de horários, rotas, localização de pontos, atualização automática e painel administrativo |
| TECNOLOGIAS PRINCIPAIS | React, Next.js, Node.js, PostgreSQL e Python |
| DATA PREVISTA DE INÍCIO | 14/05/2026 |
| DATA PREVISTA DE CONCLUSÃO | 10/12/2026 |

---

# 2. INTRODUÇÃO

O projeto Linha Certa foi idealizado com o objetivo de auxiliar usuários do transporte público urbano, especialmente estudantes, oferecendo uma plataforma moderna, intuitiva e acessível para consulta de horários, rotas, linhas e localização de ônibus.

O sistema busca solucionar problemas encontrados em sistemas terceirizados atuais, como informações desatualizadas, baixa usabilidade e ausência de mecanismos automatizados de atualização.

---

# 3. PROPÓSITO DO DOCUMENTO

Este documento possui como finalidade apresentar toda a especificação técnica do projeto Linha Certa, incluindo levantamento de requisitos, arquitetura do sistema, modelagem de banco de dados, prototipagem, definição das tecnologias utilizadas e metodologias adotadas durante o desenvolvimento.

O documento servirá como referência para as etapas de análise, desenvolvimento, testes, implantação e manutenção do sistema.

---

# 4. DESCRIÇÃO GERAL

O sistema Linha Certa será uma aplicação web responsiva desenvolvida para fornecer informações atualizadas sobre o transporte público urbano.

O sistema contará com:

- Consulta de linhas;
- Consulta de horários;
- Visualização de itinerários;
- Localização de pontos próximos;
- Painel administrativo;
- Sistema de atualização automática;
- Sistema de backup;
- Monitoramento de alterações;
- Integração com mapas;
- Armazenamento histórico das alterações.

---

# 5. OBJETIVOS DO SISTEMA

## Objetivo Geral

Desenvolver um sistema inteligente e automatizado de gerenciamento e consulta de informações do transporte público urbano.

## Objetivos Específicos

- Melhorar a acessibilidade às informações de transporte;
- Reduzir inconsistências nos horários;
- Automatizar atualizações do sistema;
- Centralizar informações do transporte público;
- Oferecer maior usabilidade e acessibilidade;
- Garantir backup e histórico das informações;
- Disponibilizar painel administrativo para gerenciamento.

---

# 6. JUSTIFICATIVA

Atualmente, muitos sistemas de transporte público apresentam problemas relacionados à desatualização das informações, interfaces pouco intuitivas e dificuldade de acesso por parte dos usuários.

O projeto Linha Certa surge como uma alternativa tecnológica moderna, utilizando automação, integração de dados e arquitetura escalável para melhorar a experiência dos usuários do transporte público.

---

# 7. USUÁRIOS DO SISTEMA

| USUÁRIO | DESCRIÇÃO |
|---|---|
| Usuário Padrão | Consulta linhas, horários e itinerários |
| Estudante | Utiliza o sistema para planejamento diário de transporte |
| Administrador | Gerencia linhas, horários e valida informações |
| Colaborador | Auxilia na atualização colaborativa dos dados |

---

# 8. ABRANGÊNCIA E SISTEMAS SIMILARES

O sistema possui características semelhantes a plataformas de mobilidade urbana, porém com foco específico no transporte público local e estudantil.

Diferenciais:

- Interface simplificada;
- Atualização automatizada;
- Sistema colaborativo;
- Melhor visualização de rotas;
- Histórico de alterações;
- Backup automatizado;
- Maior acessibilidade.

---

# 9. SUPOSIÇÕES E DEPENDÊNCIAS

- O sistema dependerá de conexão com a internet;
- O sistema utilizará APIs de mapas;
- Os usuários deverão permitir geolocalização;
- O sistema dependerá da disponibilidade do site da empresa terceirizada;
- Algumas funcionalidades dependerão de APIs externas.

---

# 10. METODOLOGIA DE DESENVOLVIMENTO

O projeto será desenvolvido utilizando metodologia ágil.

## Metodologia Adotada

- Scrum;
- Desenvolvimento incremental;
- Entregas contínuas;
- Versionamento utilizando Git;
- Controle de tarefas por Sprint.

## Etapas do Desenvolvimento

1. Levantamento de requisitos;
2. Prototipagem;
3. Modelagem do banco de dados;
4. Desenvolvimento do Front-end;
5. Desenvolvimento do Back-end;
6. Implementação do sistema de scraping;
7. Testes;
8. Deploy;
9. Monitoramento.

---

# 11. LEVANTAMENTO DE REQUISITOS

O levantamento de requisitos foi realizado visando identificar as funcionalidades essenciais do sistema e suas restrições técnicas.

Os requisitos foram classificados em:

- Requisitos Funcionais;
- Requisitos Não Funcionais;
- Regras de Negócio;
- Requisitos Técnicos.

---

# 12. REQUISITOS FUNCIONAIS

| ID | REQUISITO | DESCRIÇÃO |
|---|---|---|
| RF-001 | Cadastro de Usuário | Permitir cadastro de novos usuários |
| RF-002 | Login | Permitir autenticação no sistema |
| RF-003 | Consulta de Linhas | Exibir linhas disponíveis |
| RF-004 | Consulta de Horários | Exibir horários atualizados |
| RF-005 | Visualização de Rotas | Mostrar itinerários completos |
| RF-006 | Localização de Pontos | Mostrar pontos próximos |
| RF-007 | Favoritos | Permitir salvar locais favoritos |
| RF-008 | Atualização Automática | Atualizar dados automaticamente |
| RF-009 | Painel Administrativo | Gerenciar informações do sistema |
| RF-010 | Gerenciamento de Linhas | Cadastro e edição de linhas |
| RF-011 | Gerenciamento de Horários | Cadastro e edição de horários |
| RF-012 | Backup Automático | Gerar backups periódicos |
| RF-013 | Histórico de Alterações | Registrar alterações realizadas |
| RF-014 | Sistema de Logs | Armazenar logs do sistema |
| RF-015 | Notificações | Informar alterações importantes |

---

# 13. REQUISITOS NÃO FUNCIONAIS

| ID | REQUISITO | DESCRIÇÃO |
|---|---|---|
| RNF-001 | Usabilidade | Interface simples e intuitiva |
| RNF-002 | Performance | Resposta inferior a 5 segundos |
| RNF-003 | Compatibilidade | Compatível com Web e Mobile |
| RNF-004 | Segurança | Dados protegidos por autenticação |
| RNF-005 | Disponibilidade | Disponibilidade mínima de 95% |
| RNF-006 | Escalabilidade | Suportar crescimento gradual |
| RNF-007 | Responsividade | Adaptável a múltiplos dispositivos |
| RNF-008 | Manutenibilidade | Estrutura organizada para manutenção |
| RNF-009 | Confiabilidade | Garantia de integridade dos dados |

---

# 14. REGRAS DE NEGÓCIO

| ID | REGRA |
|---|---|
| RN-001 | Apenas administradores poderão alterar linhas e horários oficialmente |
| RN-002 | Atualizações automáticas devem ser registradas em logs |
| RN-003 | O sistema deverá manter histórico de alterações |
| RN-004 | Backups deverão ser realizados automaticamente |
| RN-005 | Usuários comuns não poderão excluir informações oficiais |

---

# 15. MODELAGEM DO SISTEMA

A modelagem do sistema será baseada em arquitetura web moderna utilizando separação em camadas.

O sistema será dividido em:

- Front-end;
- Back-end;
- Banco de dados;
- Serviço de automação;
- Serviços de integração.

---

# 16. MODELAGEM CONCEITUAL

## Principais Entidades

- Usuário;
- Linha;
- Horário;
- Itinerário;
- Ponto de Ônibus;
- Backup;
- Log;
- Notificação.

---

# 17. MODELAGEM LÓGICA

## Tabela Usuário

| CAMPO | TIPO |
|---|---|
| id | integer |
| nome | varchar |
| email | varchar |
| senha | varchar |
| tipo_usuario | varchar |

## Tabela Linha

| CAMPO | TIPO |
|---|---|
| id | integer |
| nome | varchar |
| numero | varchar |
| descricao | text |

## Tabela Horário

| CAMPO | TIPO |
|---|---|
| id | integer |
| linha_id | integer |
| horario | time |
| dia_semana | varchar |

## Tabela Logs

| CAMPO | TIPO |
|---|---|
| id | integer |
| evento | varchar |
| data_evento | timestamp |
| usuario_id | integer |

---

# 18. ARQUITETURA DO SISTEMA

## Arquitetura Geral

```text
Frontend
↓
API REST
↓
Camada de Serviços
↓
Banco de Dados
↓
Serviço de Scraping
```

## Arquitetura Utilizada

- Arquitetura em Camadas;
- Arquitetura Cliente-Servidor;
- API REST;
- Estrutura Modular.

---

# 19. ESTRUTURAMENTO EM CAMADAS

## Camada de Apresentação

Responsável pela interface do usuário.

Tecnologias:

- React;
- Next.js;
- TailwindCSS.

## Camada de Aplicação

Responsável pelas regras de negócio.

Funções:

- Validação;
- Controle de acesso;
- Processamento de dados.

## Camada de Dados

Responsável pela comunicação com o banco.

Funções:

- Persistência;
- Consultas SQL;
- Relacionamentos.

## Camada de Integração

Responsável pela integração externa.

Funções:

- Web scraping;
- APIs externas;
- Sistema de backup.

---

# 20. TECNOLOGIAS UTILIZADAS

| TECNOLOGIA | FINALIDADE |
|---|---|
| React | Interface Front-end |
| Next.js | Framework Front-end |
| TailwindCSS | Estilização |
| Node.js | Back-end |
| PostgreSQL | Banco de dados |
| Python | Web scraping |
| GitHub | Versionamento |
| Vercel | Hospedagem Front-end |
| Railway | Hospedagem Back-end |

---

# 21. PROTOTIPAGEM

A prototipagem do sistema será realizada utilizando Figma.

## Telas previstas

- Tela Inicial;
- Tela de Login;
- Tela de Cadastro;
- Tela de Consulta de Linhas;
- Tela de Consulta de Horários;
- Painel Administrativo;
- Tela de Logs;
- Tela de Backup;
- Tela de Rotas.

---

# 22. DIAGRAMA DE CASOS DE USO

## Casos de uso principais

- Realizar Login;
- Consultar Linhas;
- Consultar Horários;
- Visualizar Rotas;
- Atualizar Informações;
- Gerenciar Usuários;
- Gerenciar Linhas;
- Gerenciar Horários.

---

# 23. DIAGRAMA DE CLASSES

## Classes principais

- Usuário;
- Linha;
- Horário;
- Itinerário;
- Ponto;
- Log;
- Backup;
- Notificação.

---

# 24. MVP DO SISTEMA

## Funcionalidades mínimas

- Cadastro de usuários;
- Login;
- Consulta de linhas;
- Consulta de horários;
- Banco de dados;
- Sistema de scraping inicial;
- Painel administrativo básico.

---

# 25. WEB SCRAPING E AUTOMAÇÃO

O sistema utilizará automação para coleta periódica das informações disponibilizadas pela empresa terceirizada.

## Tecnologias previstas

- Python;
- BeautifulSoup;
- Selenium;
- Playwright.

## Fluxo de atualização

```text
Site da Empresa
↓
Robô de Coleta
↓
Validação de Dados
↓
Banco de Dados
↓
Atualização do Sistema
```

---

# 26. BACKUP E VERSIONAMENTO

O sistema deverá realizar backup automático das informações.

## Funcionalidades

- Backup diário;
- Histórico de versões;
- Restauração de dados;
- Registro de alterações.

## Controle de versão

Será utilizado Git e GitHub para versionamento do código-fonte.

---

# 27. TESTES DO SISTEMA

## Tipos de testes

- Teste funcional;
- Teste de integração;
- Teste de usabilidade;
- Teste de performance;
- Teste de segurança;
- Teste responsivo.

---

# 28. DEPLOY E HOSPEDAGEM

## Hospedagem Front-end

- Vercel.

## Hospedagem Back-end

- Railway;
- Render.

## Banco de Dados

- PostgreSQL em nuvem.

## Recursos adicionais

- SSL;
- CDN;
- Variáveis de ambiente;
- Logs de produção.

---

# 29. MONITORAMENTO E MANUTENÇÃO

Após o deploy, o sistema deverá possuir:

- Monitoramento de disponibilidade;
- Monitoramento de erros;
- Logs do sistema;
- Atualizações contínuas;
- Correções de bugs;
- Melhorias evolutivas.

---

# 30. CONSIDERAÇÕES FINAIS

O projeto Linha Certa busca modernizar o acesso às informações do transporte público urbano através de tecnologias web modernas, automação e integração inteligente de dados.

A utilização de arquitetura em camadas, modelagem estruturada e metodologias ágeis permitirá maior escalabilidade, organização e facilidade de manutenção do sistema.

---

# 31. REFERÊNCIAS

- UML;
- IEEE Std-830;
- Engenharia de Software;
- Arquitetura de Software;
- Desenvolvimento Web Moderno;
- Sistemas de Geolocalização;
- APIs REST;
- PostgreSQL Documentation;
- React Documentation;
- Node.js Documentation;
- Python Documentation.

