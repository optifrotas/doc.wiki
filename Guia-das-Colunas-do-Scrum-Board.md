# 📘 **Guia das Colunas do Scrum Board**

Este documento descreve a função de cada coluna do nosso board Kanban, garantindo que PM e equipe técnica utilizem o mesmo fluxo e critérios.
O objetivo é manter previsibilidade, padronização e qualidade nas entregas do produto.

---

# 🟦 **Backlog / To Triage**

**O que é:**
Espaço onde entram todas as novas ideias, pedidos, bugs e sugestões ainda sem avaliação.

**Responsável principal:** PM

**Quando usar:**

* Criação de qualquer item novo
* Itens ainda não analisados ou priorizados

**Não deve conter:**

* Histórias com critérios de aceite
* Itens já prontos para desenvolvimento

---

# 🟩 **Ready for Discovery**

**O que é:**
Lista de itens que o PM deve detalhar nas próximas sessões de discovery/refinamento.

**Responsável:** PM

**Quando usar:**

* O item foi priorizado para análise futura
* Ainda não começaram os detalhamentos

**Saída esperada:**

* Item move para **Discovery (PM)** quando o trabalho começa

---

# 🟧 **Discovery (PM)**

**O que é:**
O PM está escrevendo a história:

* descrição
* critérios de aceite
* regras de negócio
* dependências
* impacto no produto

**Responsável:** PM

**Quando usar:**

* PM está refinando o item
* Validações com usuários, stakeholders ou com o Dev Lead (você)

**Saída esperada:**
História completa e pronta para validação técnica.

---

# 🟨 **Ready for Dev**

**O que é:**
A história atingiu o **Definition of Ready (DoR)** e está pronta para desenvolvimento.

**Responsável:** PM + Dev Lead

**Requisitos mínimos:**

* Descrição clara
* Critérios de aceite objetivos
* Regras de negócio definidas
* Dependências resolvidas
* Impacto técnico validado
* Sem ambiguidades

**Quando usar:**

* O trabalho está pronto para ser iniciado pelo time técnico

---

# 🟦 **To Do**

**O que é:**
Primeira coluna de trabalho do time de desenvolvimento.
Aqui ficam apenas itens prontos para começar.

**Responsável:** Dev Lead / Time Técnico

**Quando usar:**

* História validada tecnicamente
* Pronta para iniciar implementação

---

# 🟪 **In Progress**

**O que é:**
O item está sendo ativamente desenvolvido.

**Responsável:** Desenvolvedor

**Inclui:**

* Desenvolvimento backend
* Desenvolvimento frontend
* Ajustes de banco
* Testes locais

**Boas práticas:**

* Sempre existir alguém claramente responsável pelo card
* Evitar muitos itens simultâneos (WIP control)

---

# 🟫 **Code Review**

**O que é:**
Código implementado e aguardando revisão por outro desenvolvedor ou pelo Dev Lead.

**Responsável:** Dev Lead / Revisores

**Checklist mínimo:**

* PR aberto
* Testes passando
* Código limpo
* Logs e validações corretas
* Sem quebras de contrato da API

---

# 🟩 **Test**

**O que é:**
O item está em fase de teste funcional e técnico.

**Responsável:** Dev Lead ou QA (se existir)

**Passos comuns:**

* Testes manuais
* Testes com dados reais
* Validação de fluxos complexos
* Avaliação de integrações (ex.: telemetria OnixSat/Traccar, Mercado Pago, OSRM, WebSocket etc.)

---

# 🟦 **Homologação (UAT)**

**O que é:**
Ambiente onde o **Product Manager valida a entrega** conforme os critérios de aceite.

**Responsável:** PM

**Quando usar:**

* Após finalizar testes técnicos
* Antes de marcar como pronto para deploy

**O PM verifica:**

* A entrega cumpre os critérios de aceite?
* A regra de negócio está correta?
* UX e fluxo estão adequados?

**Resultado possível:**

* Aprovado → vai para **Pronto para Deploy**
* Reprovado → volta para **To Do** com comentários

---

# 🟩 **Pronto para Deploy**

**O que é:**
O item está totalmente aprovado e aguardando publicação no ambiente de produção.

**Responsável:** Dev Lead

**Quando usar:**

* A feature passou por testes técnicos + UAT
* Apenas falta incluir na próxima release

**Importância:**
Mantém controle do que **já está pronto**, mas **não entrou em prod ainda**.

---

# 🟦 **Done**

**O que é:**
O item foi publicado em produção e está disponível para o usuário final.

**Responsável:** Tech Lead / PM

**Checklist de saída:**

* Em produção
* Testado pós-deploy
* Documentação atualizada
* Métricas monitoradas (quando aplicável)

---

# 🎯 **Resumo Visual Final**

```
Backlog
↓
Ready for Discovery
↓
Discovery (PM)
↓
Ready for Dev
↓
To Do
↓
In Progress
↓
Code Review
↓
Test
↓
Homologação (UAT)
↓
Pronto para Deploy
↓
Done
```

---
