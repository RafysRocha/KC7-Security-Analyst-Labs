# 🌐 Laboratório 03 - CloutHaus: As Redes Sociais Levam a Compromissos

## 📌 Objetivo

Investigar os riscos associados à exposição excessiva de informações em redes sociais e compreender como essas informações podem ser utilizadas por atacantes em campanhas de phishing e engenharia social.

## 🎯 Cenário

A investigação envolve Afomiya Storm, uma influenciadora digital em ascensão que compartilha grande parte de sua rotina e informações pessoais em redes sociais.

Durante o laboratório, foi necessário analisar informações públicas, identificar possíveis vetores de ataque e investigar evidências presentes nos dados corporativos da empresa CloutHaus.

---

## 🛠️ Competências Desenvolvidas

- OSINT (Open Source Intelligence)
- Análise de Phishing
- Engenharia Social
- KQL (Kusto Query Language)
- Investigação de Incidentes
- Correlação de Dados
- Threat Hunting

---

## 🔎 Evidência 01 - Coleta de Informações Públicas

![Coleta de informações públicas](cloudhaus01.png)

Foi analisado o perfil público da influenciadora Afomiya Storm.

### Informações observadas

- Mais de 700 mil seguidores.
- Uso de endereço de e-mail público para contatos comerciais.
- Grande exposição de informações pessoais.
- Alto potencial para ataques direcionados.

### Risco Identificado

A divulgação pública de informações de contato pode facilitar campanhas de spear phishing e tentativas de engenharia social.

---

## 🎣 Evidência 02 - Identificação de Indicadores de Phishing

![Análise de Phishing](cloudhaus02.png)

Durante a investigação foram analisadas mensagens recebidas pela influenciadora.

### Indicadores encontrados

- Linguagem com senso de urgência.
- Pressão para ação imediata.
- Comunicação voltada para tomada rápida de decisão.
- Características comuns em campanhas de phishing.

### Conclusão

A análise demonstrou a importância de avaliar cuidadosamente mensagens recebidas, especialmente quando envolvem solicitações urgentes ou inesperadas.

---

## 📊 Evidência 03 - Investigação com KQL

![Consulta KQL](cloudhaus03.png)

### Consulta utilizada

```kql
Employees
| where name contains "afomiya"
```

### Resultado

A consulta localizou o registro da influenciadora na base corporativa da CloutHaus.

Informações identificadas:

- Nome do usuário.
- Endereço de e-mail corporativo.
- Endereço IP associado.
- Informações de autenticação.
- Relação com a empresa.

### Objetivo da Consulta

Correlacionar informações públicas com registros internos para auxiliar na investigação de possíveis ameaças envolvendo a colaboradora.

---
---

## 🔐 Evidência 04 - Verificação de Autenticação Multifator

![MFA](cloudhaus04.png)

Durante a investigação foi identificado o perfil corporativo da influenciadora Afomiya Storm na organização CloutHaus.

### Consulta Utilizada

```kql
Employees
| where name contains "afomiya"
| distinct role
```

### Resultado

- Usuário identificado com sucesso.
- Associação do perfil corporativo confirmada.
- Verificação de informações relevantes para análise de segurança da conta.

### Importância

A autenticação multifator (MFA) é uma das principais defesas contra comprometimento de contas, especialmente para usuários com grande exposição pública.

---

## 📧 Evidência 05 - Investigação de E-mail Suspeito

![Phishing](cloudhaus05.png)

Foi realizada uma busca pelos e-mails relacionados a uma suposta parceria comercial enviada à influenciadora.

### Consulta Utilizada

```kql
Email
| where recipient == "afomiya_storm@clouthaus.com"
| where subject contains "Dior"
      or links contains "DIOR.com"
```

### Resultado

Foram localizadas mensagens relacionadas à proposta de parceria.

### Observações

- O e-mail apare
- ntava legitimidade.
- assunto explorava uma oportunidade atrativa.
- Existiam indícios de tentativa de phishing direcionado (spear phishing).

### Conceito Aplicado

Spear Phishing: técnica em que o atacante personaliza mensagens para aumentar a probabilidade de sucesso do golpe.

---

## 🌍 Evidência 06 - Análise de Domínio Suspeito

 ![Domínio identificado](cloudhaus06.png)

Após identificar que a vítima acessou um link suspeito, foi iniciada uma investigação utilizando registros Passive DNS.

### Consulta Utilizada

```kql
PassiveDns
| where domain contains "super-brand-offer.com"
```

### Resultado

Domínio identificado:

```text
super-brand-offer.com
```

Endereço IP associado:

```text
198.51.100.12
```

### Objetivo da Análise

Correlacionar o domínio utilizado na tentativa de phishing com sua infraestrutura de hospedagem.

### Importância

A análise de Passive DNS permite:

- Descobrir infraestrutura utilizada por atacantes.
- Correlacionar campanhas maliciosas.
- Identificar domínios relacionados.
- Apoiar atividades de Threat Intelligence.

---

---

## 🕵️ Evidência 07 - Reconhecimento e Coleta de Informações (OSINT)

![OSINT](cloudhaus07.png)

Durante a investigação foram analisados registros de atividade web para identificar possíveis buscas realizadas pelo atacante.

### Consulta Utilizada

```kql
InboundNetworkEvents
| where url contains "hack"
```

### Resultado Encontrado

Foi identificado o seguinte padrão de busca:

```text
https://clouthaus.com/search=How+to+hack+an+influencer's+location+from+their+Instagram+story
```

### Análise

O registro indica uma tentativa de obter informações sobre como descobrir a localização de uma pessoa através das informações disponíveis em Stories do Instagram.

### Técnicas Relacionadas

- OSINT (Open Source Intelligence)
- Reconhecimento (Reconnaissance)
- Engenharia Social
- Coleta de Informações Públicas

### Impacto

Informações aparentemente inocentes publicadas em redes sociais podem ser utilizadas para:

- Identificação de localização física;
- Criação de perfis comportamentais;
- Planejamento de campanhas de phishing;
- Ataques direcionados contra indivíduos de alto perfil.

### Aprendizado

O laboratório demonstrou que o comprometimento muitas vezes começa muito antes de um ataque técnico, iniciando-se pela coleta de informações públicas disponíveis na internet.

---

## 🎯 Conclusão Geral do Laboratório

Neste cenário foi possível acompanhar uma investigação completa envolvendo exposição em redes sociais, phishing direcionado e análise de infraestrutura maliciosa.

### Etapas Realizadas

✅ Identificação de informações públicas da vítima

✅ Análise de riscos relacionados às redes sociais

✅ Investigação de e-mails suspeitos

✅ Identificação de tentativas de phishing

✅ Consulta a registros corporativos

✅ Correlação de dados utilizando KQL

✅ Investigação de domínios maliciosos

✅ Análise de infraestrutura por Passive DNS

✅ Identificação de atividades de reconhecimento (OSINT)

### Competências Demonstradas

- Security Operations Center (SOC)
- Threat Hunting
- OSINT
- Análise de Logs
- Análise de Phishing
- Investigação Digital
- Kusto Query Language (KQL)
- Correlação de Eventos
- Inteligência de Ameaças

### Status

✅ Laboratório concluído com sucesso.

## 🎯 Conclusão da Investigação

Durante este laboratório foi possível acompanhar um cenário realista de comprometimento iniciado por engenharia social.

### Principais descobertas

✅ Coleta de informações públicas (OSINT)

✅ Identificação de perfil corporativo

✅ Investigação de e-mails suspeitos

✅ Análise de phishing direcionado

✅ Correlação de dados corporativos

✅ Investigação de domínio malicioso

✅ Consulta e análise utilizando KQL

### Aprendizados

O laboratório demonstrou como informações publicamente disponíveis podem ser utilizadas por atacantes para construir campanhas altamente convincentes de phishing e engenharia social.

Além disso, reforçou a importância de controles como:

- MFA
- Treinamento de conscientização
- Validação de domínios
- Monitoramento de e-mails
- Threat Hunting

  


## ✅ Conhecimentos Aplicados

- Coleta de informações públicas
- Identificação de riscos de exposição digital
- Reconhecimento de técnicas de phishing
- Consultas básicas em KQL
- Análise de registros corporativos
- Correlação de evidências

---

## 📚 Tecnologias Utilizadas

- KC7 Cyber
- Kusto Query Language (KQL)
- Técnicas de OSINT
- Investigação de Segurança

---

## ✅ Status

Concluído com sucesso.
