# INTRODUÇÃO - RESUMO

Security Operation Center (SOC) é o nome dado ao time de segurança da informação responsável por monitorar o ambiente organizacional. Sua finalidade é detectar, analizar e responder aos incidentes de cibersegurança com o apoio de tecnologias, pessoas e processos.

Existem diferentes modelos de SOC que uma empresa pode adotar dependendo de seus requisitos e orçamento disponível.

Alguns deles são:

* In-house SOC
  * A empresa dispõe do seu próprio time de cybersecurity que terá a função de SOC, neste caso o orçamento é um ponto de atenção para a empresa.
  
* Virtual SOC
  * O time de cybersecurity não possui um ambiente próprio de trabalho, sendo assim, trabalham remotamente em diferentes localidades.
  
* Co-managed SOC
  * Consiste em um SOC interno trabalhando em conjunto com um Managed Security Service Privider (MSSP) externo à organização, neste modelo a coordenação das equipes internas e externas é muito importante.

* Command SOC
  * Neste modelo, um grupo de analistas seniores supervisionam SOC's menores numa grande região, modelo utilizado principalmente em Provedores de Telecomunicação e Agências de Defesa.


Para possuir um SOC de sucesso é necessário que haja uma forte relação entre pessoas, processos e tecnologia:

* **_Pessoas_**

Os analistas que fazem parte do SOC precisam ser treinados e familiarizados com diferentes tipos de alertas e cenários de ataque, além de serem totalmente adaptáveis as ameaças que surgem diariamente e dispostos a demandar algum tempo realizando pesquisas eficazes.

* **_Processos_**

Para ganhar maturidade é preciso estar alinhado com diferentes tipos de requisitos de segurança, como: NIST, PCI e HIPAA. Processos exigem extrema padronização de ações para garantir que nada passe despercebido e nenhum ponto que deveria haver atenção está sendo deixado de lado.

* **_Tecnologias_**

É necessário acompanhar o mercado e as movimentações tecnológicas para encontrar a melhor solução de segurança para a realidade do negócio em que está inserido.


Os papéis de cada analista do time SOC e sua Matriz de responsabilidade, precisam ser bem estabelecidos:

* **_SOC Analyst_**

Geralmente divididos por níveis (N1, N2, N3), de acordo com a estrutura do SOC e capacidade técnica dos analistas. Sua responsabilidade principal é classificar um alerta, buscar sua causa raiz e recomendar medidas corretivas.

* **_Incident Responder_**

O Incident Response Officer é o analista que participará da tecção de ameaças, realiza a avaliação inicial de violações de segurança.

* **_Threat Hunter_**

Este membro da equipe tem o propósito de encontrar vulnerabilidades antes que um hacker (Black-hat, Gray-hat) possa explorá-lo.

* **_Security Engineer_**

Mantém a infraestrutura da solução de SIEM (Security Information and Event Management) e produtos do SOC, esta pessoa é responsável por realizar as configurações de integração entre as soluções, por exemplo, preparar a conexão entre SIEM e SOAR (Security orchestration, automation and response).

* **_SOC Manager_**

Tem função de gestão, reunindo algumas responsabilidades principais, como, orçamentárias, estratégicas, liderança e gestão da operação, este nível não lida com a parte técnica e sim com a parte executiva.

# SOC ANALYST - RESPONSABILIDADES

Analistas do SOC são os primeiros a investigar as ameaças identificadas nos sistemas/rede organizacionais, quando necessário realiza o escalonamento dos incidentes para analistas de níveis técnicos superiores tornando possível a contenção da ameaça.

Algumas de suas funções de rotina são:
Examinar alertas do SIEM determinando quais ameaças são reais ou falsos positivos, utilizando diferentes produtos, serviços e soluções de segurança como: Endpoint Detection and Response (EDR), Extended Detection and Response (XDR) Log Management e SOAR.

Porém, é importante que um analista de SOC não dependa de ferramentas ou produtos de segurança para analisar corretamente as ameaças. Para que isso seja possível o profissional deve buscar competências em uma gama de setores, sendo alguns deles:

* **_Operating Systems (O.S.)_**

Para detectar um comportamento anormal no sistema é necessário que primeiramente o analista possa identificar um comportamento normal, por isso, é importante conhecer o básico da lógica de funcionamento de Sistemas Operacionais Windows/Linux.

* **_Network_**

No dia-a-dia, o analista terá contato uma série de endereços IP's e URL's maliciosas e precisará avaliar se algum dispositivo interno está tentando realizar conexão com esses endereços, por isso é necessário entender o básico sobre rede de computadores e protocolos.

* **_Malware Analysis_**

Em algum momento o analista encontrará um software malicioso na rede, para entender seu objetivo será necessário ter certas habilidades relacionadas a Malware Analysis e principalmente uma boa lógica de programação para entender o mínimo de seu comportamento e exploração.

* **_Thinking outside the box_**

Uma das habilidades que considero mais importantes para um analista de SOC é pensar de forma criativa, pois os vetores de ataques mudam frequentemente, e pensar fora da caixa na maioria das vezes traz linhas de pensamento e soluções que não poderiam ser encontradas de outra forma.

# SOLUÇÕES E SERVIÇOS DE SEGURANÇA UTILIZADAS

Na profissão de SOC algumas soluções e serviços de segurança são frequentemente utilizadas em sua rotina de trabalho, entre elas temos: SIEM, SOAR, EDR, XDR, LOG MANAGEMENT, Threat Inteligence, etc.

* **_SIEM_**
É uma solução de segurança que provê logs em tempo real de eventos ocorridos no ambiente para que a partir de regras configuradas anteriormente seja possível detectar ameaças à segurança, os logs coletados podem ser filtrados para trazer melhor visualização de um evento específico ou série de eventos relacionados, a partir da análise desses logs, um analista de SOC determina quais deles são ameaças reais ou falsos positivos.

* Algumas soluções conhecidas são: IBM QRadar, ArcSight ESM, FortiSIEM, Splunk, entre outros.

![ArcSight ESM](https://www.google.com/imgres?imgurl=https%3A%2F%2Fwww.predictiveanalyticstoday.com%2Fwp-content%2Fuploads%2F2017%2F06%2FArcSight-1000x610.jpg&imgrefurl=https%3A%2F%2Fwww.predictiveanalyticstoday.com%2Farcsight-esm%2F&tbnid=TamzvhE2VO66zM&vet=12ahUKEwj7tLfKoPD8AhVAN7kGHQVfBZYQMygDegUIARDGAQ..i&docid=h0fCiSgLz06jiM&w=1000&h=610&q=ArcSight%20ESM&hl=pt-BR&ved=2ahUKEwj7tLfKoPD8AhVAN7kGHQVfBZYQMygDegUIARDGAQ)


