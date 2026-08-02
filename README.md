# 🚀 ALYZ — Estudo de Caso Aprofundado de UX Research & Arquitetura de Informação

## 📌 Visão Geral do Projeto

Este repositório contém a documentação completa e detalhada do processo de **UX Research** aplicado ao projeto **ALYZ**, desenvolvido como o desafio final do bootcamp da **Digital Innovation One (DIO)**.

O ALYZ é um ecossistema digital focado em **estruturação e engenharia digital**. O desafio de design e engenharia do projeto é unificar múltiplos serviços e módulos operacionais distintos sob uma mesma linguagem visual e operacional. A arquitetura de produto adota o padrão de **Single-Page Application (SPA)** para garantir alta performance e navegação contínua.

O objetivo fundamental desta pesquisa foi **validar se uma arquitetura SPA com layout operacional unificado reduz a carga cognitiva do usuário e acelera a curva de aprendizado ao alternar entre diferentes serviços.**

---

## 📋 Sumário Executivo

1. [Contexto do Problema](#1-contexto-do-problema)
2. [Metodologia de Pesquisa](#2-metodologia-de-pesquisa)
    * [Objetivos e Hipóteses](#objetivos-e-hipóteses)
    * [Matriz CSD e Planejamento](#matriz-csd-e-planejamento)
3. [Fase de Campo: Recrutamento e Entrevistas](#3-fase-de-campo-recrutamento-e-entrevistas)
4. [Análise de Dados: Sintetizando Descobertas](#4-análise-de-dados-sintetizando-descobertas)
    * [Diagrama de Afinidade](#diagrama-de-afinidade)
5. [Definição de Personas e Jornada do Usuário](#5-definição-de-personas-e-jornada-do-usuário)
6. [Resultados e Validação de Hipóteses](#6-resultados-e-validação-de-hipóteses)
7. [Recomendações e Próximos Passos (UI/UX)](#7-recomendações-e-próximos-passos-uiux)
8. [Ferramentas e Entrega Técnica](#8-ferramentas-e-entrega-técnica)

---

## 1. Contexto do Problema

Ferramentas de engenharia digital e gestão operacional frequentemente enfrentam o problema da fragmentação de experiência. Quando novos módulos são implementados sem um Design System rigoroso, ocorrem:

* **Alto Custo de Aprendizado:** O usuário precisa recalibrar sua navegação a cada novo módulo acessado.
* **Inconsistência de Fluxo:** Ações primárias e botões mudam de posição, gerando erros operacionais.
* **Quebra de Contexto:** A navegação com recarregamento completo de página interrompe a linha de raciocínio.

O **ALYZ** resolve essas dores adotando uma arquitetura SPA onde todos os módulos compartilham a mesma **estrutura operacional padrão**.

---

## 2. Metodologia de Pesquisa

A abordagem adotada foi **qualitativa**, visando compreender os padrões comportamentais e as motivações dos usuários ao interagir com o ecossistema.

### Objetivos e Hipóteses

* **Objetivo Primário:** Avaliar a eficiência da arquitetura SPA unificada do ALYZ na redução do tempo de aprendizado e aumento da fluidez de navegação.
* **Hipótese 1:** Um layout operacional consistente para múltiplos serviços reduz a necessidade de treinamentos ou tutoriais extensos.
* **Hipótese 2:** A transição de rotas via SPA sem reload diminui a taxa de erros e a fadiga de decisão.

### Matriz CSD e Planejamento

* **Certezas:**
  * Recarregamentos completos de página geram atrito na navegação diária.
  * Navegação lateral fixa proporciona maior estabilidade espacial.
* **Suposições:**
  * Reutilizar a estrutura operacional diminui drasticamente a curva de aprendizado.
  * Hierarquia visual padronizada é mais intuitiva que menus expansivos profundos.
* **Dúvidas:**
  * Qual o indicador visual mais eficiente para reforçar o módulo ativo no cabeçalho?
  * Alta densidade de dados na SPA pode gerar sobrecarga cognitiva se mal distribuída?

---

## 3. Fase de Campo: Recrutamento e Entrevistas

Foram realizadas **entrevistas semiestruturadas em profundidade** com participantes alinhados ao perfil técnico e operacional do ecossistema:

| Participante | Perfil Profissional | Contexto de Uso | Duração | Canal |
| :--- | :--- | :--- | :--- | :--- |
| **P1** | Desenvolvedor Full-Stack | Utilização de dashboards técnicos e SPAs | 35 min | Google Meet |
| **P2** | Gestor de Engenharia | Acompanhamento de dados de múltiplos projetos | 40 min | Google Meet |
| **P3** | Analista Operacional | Preenchimento de formulários e análise de dados | 30 min | Google Meet |

---

## 4. Análise de Dados: Sintetizando Descobertas

### Diagrama de Afinidade

Os dados qualitativos extraídos das transcrições foram sintetizados em três clusters principais:

1. **Previsibilidade de Layout:**
   * *Achado:* A localização previsível de elementos operacionais entre diferentes módulos aumentou a confiança no uso.
   * *Insight:* A consistência visual reduz o tempo de hesitação antes do clique.
2. **Respostas do Sistema:**
   * *Achado:* A transição instantânea da SPA eliminou a percepção de espera.
   * *Insight:* A velocidade de resposta da interface atua diretamente na satisfação do usuário.
3. **Sinalização Contextual:**
   * *Achado:* Identificada a necessidade de um indicador claro de contexto no cabeçalho superior para confirmar o módulo ativo.
   * *Insight:* Breadcrumbs e títulos destacados são essenciais em SPAs multi-serviço.

---

## 5. Definição de Personas e Jornada do Usuário

### Persona: Analista Digital / Engenheiro

> *"Ferramentas de trabalho precisam ser diretas. Preciso abrir a tela, localizar a informação e executar a tarefa sem distrações de layout."*

* **Objetivos:** Alternar entre módulos operacionais com rapidez e previsibilidade.
* **Dores:** Mudanças repentinas de layout entre telas, poluição visual e lentidão no carregamento.

### Mapeamento de Jornada (Navegação no ALYZ)

<img width="525" height="272" alt="image" src="https://github.com/user-attachments/assets/5d43d6f7-d755-41ae-8632-b55e99e61455" />

---

## 6. Resultados e Validação de Hipóteses

1. **Hipótese 1 (Layout Consistente):** **CONFIRMADA.** A padronização operacional dos serviços permitiu que os usuários navegassem entre módulos distintos sem necessidade de adaptação prévia.
2. **Hipótese 2 (Performance da SPA):** **CONFIRMADA.** A ausência de recarregamento de página foi apontada como diferencial chave para o fluxo contínuo de trabalho.

---

## 7. Recomendações e Próximos Passos (UI/UX)

- [x] **Consolidação do Layout Operacional:** Fixar a estrutura padrão para todos os serviços do ALYZ no Design System.
- [ ] **Aprimoramento do Header:** Implementar breadcrumbs responsivos e destaque visual do módulo ativo.
- [ ] **Feedback de Carregamento:** Adicionar *skeleton screens* para chamadas assíncronas de dados na SPA.
- [ ] **Documentação de Tokens:** Finalizar a especificação de componentes e tokens de design no Figma.

---

## 8. Ferramentas e Entrega Técnica

* **Figma:** Modelagem da arquitetura de informação, fluxos de tela e Design System.
* **Google Meet:** Condução das entrevistas e coleta de dados qualitativos.
* **Git / GitHub:** Versionamento, documentação e entrega final do projeto.

---
Desenvolvido por Lucas Padroni como entregável para o Bootcamp da Digital Innovation One (DIO).
