# Itens de Configuração (ICs)

## 1. Modelo MVC para Aplicação Móvel

- **Autor:** Equipe de Desenvolvimento  
- **Objetivo:** Estabelecer a estrutura de organização do código-fonte para o aplicativo móvel, utilizando o padrão MVC (Model-View-Controller) para separar a lógica de negócio, a apresentação e o controle da aplicação.  
- **Descrição das Alterações:** Implementação do modelo MVC na codificação do aplicativo móvel, proporcionando melhor organização do código e facilitando futuras atualizações e manutenções. O modelo MVC ajudará a separar as preocupações relacionadas ao gerenciamento de dados, interface do usuário e controle da aplicação, tornando o aplicativo mais escalável e fácil de entender.  
- **Responsável pela Revisão:** Tech Lead  

---

## 2. Integração com APIs de Notificação

- **Autor:** Equipe de Desenvolvimento  
- **Objetivo:** Implementar notificações push no aplicativo para manter os usuários informados sobre eventos importantes.  
- **Descrição das Alterações:** Desenvolvimento de integração com serviços de notificação como Firebase Cloud Messaging (FCM) para envio de notificações push. Isso permitirá que os usuários recebam alertas sobre atualizações, lembretes e eventos importantes diretamente em seus dispositivos.  
- **Responsável pela Revisão:** Tech Lead  

---

## 3. Integração com IA e Módulo de Recomendação de Atividades

- **Autor:** Equipe de Desenvolvimento  
- **Objetivo:** Implementar e integrar APIs para captura de dados do usuário e sugerir atividades para melhoria do bem-estar com base na análise comportamental.  
- **Descrição das Alterações:** Desenvolvimento de integração com APIs e frameworks de IA para análise de padrões comportamentais. Isso permitirá um monitoramento contínuo e sugestões personalizadas para os usuários, incluindo pausas, exercícios, técnicas de respiração e mudanças na rotina.  
- **Responsável pela Revisão:** Tech Lead  

---

## 4. Integração com Google Calendar e Outlook

- **Autor:** Equipe de Desenvolvimento  
- **Objetivo:** Permitir a sincronização de atividades e lembretes do aplicativo com os calendários do usuário e do especialista em saúde mental.  
- **Descrição das Alterações:** Implementação de integração com Google Calendar e Outlook Calendar, possibilitando que os usuários sincronizem eventos e recebam notificações diretamente em seus calendários pessoais. Para os especialistas, essa integração permitirá melhor gerenciamento da agenda e disponibilidade de horários para consultas. Além disso, permitirá à IA organizar melhor as reuniões do usuário com base na sua agenda.  
- **Responsável pela Revisão:** Tech Lead  

---

## 5. Módulo de Formulários Semanais

- **Autor:** Equipe de Desenvolvimento  
- **Objetivo:** Coletar dados sobre o bem-estar do usuário por meio de questionários semanais.  
- **Descrição das Alterações:** Implementação de formulários automáticos que serão enviados aos usuários a cada semana. As respostas fornecerão insights sobre o bem-estar e permitirão ajustes nas recomendações personalizadas.  
- **Responsável pela Revisão:** Tech Lead  

---

## 6. Agendamento e Realização de Consultas com Especialistas

- **Autor:** Equipe de Desenvolvimento  
- **Objetivo:** Permitir que os usuários agendem e realizem consultas com especialistas em saúde mental diretamente pelo aplicativo.  
- **Descrição das Alterações:** Implementação de um sistema de agendamento que permitirá que os usuários escolham horários disponíveis para sessões com profissionais de saúde mental. A funcionalidade incluirá lembretes automáticos, integração com chamadas de vídeo para consultas remotas e sincronização com Google Calendar e Outlook para melhor organização da agenda dos especialistas.  
- **Responsável pela Revisão:** Tech Lead  

---

## 7. Sistema de Feedback do RH e Especialista para o Usuário

- **Autor:** Equipe de Desenvolvimento  
- **Objetivo:** Fornecer ao usuário insights valiosos por meio de feedbacks fornecidos por profissionais de RH e especialistas em saúde mental.  
- **Descrição das Alterações:** Criação de um sistema onde RH e especialistas possam registrar observações, orientações e recomendações ao usuário com base em seu comportamento, formulários e consultas. O feedback será acessível ao usuário dentro do aplicativo, promovendo maior engajamento e autoconsciência.  
- **Responsável pela Revisão:** Tech Lead  

---

## 8. Sistema de Autenticação e Segurança de Dados

- **Autor:** Equipe de Desenvolvimento  
- **Objetivo:** Garantir a privacidade e segurança das informações dos usuários.  
- **Descrição das Alterações:** Implementação de autenticação segura (OAuth 2.0, autenticação via Google/Microsoft) e criptografia de dados sensíveis. Isso é essencial para manter a confidencialidade dos dados pessoais e médicos dos usuários.  
- **Responsável pela Revisão:** Tech Lead  

---

# Sistema de Gestão de Configuração

## Controle de Alterações

O controle de alterações desempenha um papel crucial no desenvolvimento do aplicativo, garantindo qualidade e adaptações contínuas às necessidades. Este processo é fundamental para gerenciar as mudanças que ocorrem ao longo do ciclo de vida do projeto, desde a identificação inicial das necessidades até a implementação e avaliação das alterações propostas.

Esse controle começa identificando as demandas dos usuários e oportunidades de melhoria no aplicativo, através dos feedbacks fornecidos por eles. Cada proposta de alteração é rigidamente avaliada pela equipe, levando em consideração fatores como relevância, viabilidade técnica e impacto potencial sobre a experiência do usuário.

Após a aprovação do gerente, as alterações são passadas para o Tech Lead e os desenvolvedores para implementação, seguindo as melhores práticas e padrões estabelecidos. Os testes são conduzidos para garantir que as alterações não contenham falhas ou afetem negativamente as funcionalidades do aplicativo. Além disso, todas as alterações são devidamente documentadas em nosso repositório do GitHub, garantindo transparência e rastreabilidade ao longo do desenvolvimento do aplicativo.

---

## Controle de Versão

**Versão atual:** `1.0`

O processo de versionamento é essencial para garantir uma gestão eficaz das diferentes versões do software.

Utilizaremos as seguintes ferramentas:

- **Jira:** Gerenciamento de versões, acompanhamento de issues e rastreamento de mudanças.  
- **Trello:** Documentação das funcionalidades e organização visual das alterações.  
- **Git:** Versionamento do código-fonte, controle de commits e releases.

Com essa abordagem, garantimos um fluxo de trabalho claro e organizado, permitindo uma gestão eficiente das diferentes versões do software e facilitando a colaboração entre os membros da equipe.