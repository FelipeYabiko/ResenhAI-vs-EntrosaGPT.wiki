# CredFácil: Arquitetura de Inteligência de Crédito Aberto e Operações de Campo Acessíveis

## Resumo
Este documento especifica a plataforma **POS-Intel**: um sistema acessível e orientado a dados para inteligência de crédito e automação de fluxos de trabalho. O POS-Intel integra conjuntos de dados financeiros públicos em tempo real (Receita Federal, Banco Central do Brasil e IBGE) com automação de vendas em campo e diretrizes de acessibilidade (WCAG 2.1 AA) para otimizar a distribuição de credenciamento (maquininhas) e a originação de crédito.

### Status deste Memorando
Este documento especifica um protocolo na trilha de padrões para a comunidade. A distribuição deste memorando é ilimitada.

---

## Diagrama da Arquitetura

```text
       +---------------------------------+
       |  Trilha: Pagamentos & Finanças  |
       +---------------------------------+
                        |
      +-----------------+-----------------+-----------------+
      |                 |                 |                 |
      v                 v                 v                 v
+-----------+   +---------------+   +---------------+   +-----------+
|   DADOS   |   | MOTOR CRÉDITO |   |  PIPELINE DE  |   |    UX     |
|  (APIs)   |   |     E POS     |   |  COMUNICAÇÃO  |   |  (WCAG)   |
+-----------+   +---------------+   +---------------+   +-----------+
      |                 |                 |                 |
   [Público]   [Scoring Determinístico] [Tempo Real]        |
```

---

## 1. Introdução
Vendedores de campo focados na distribuição de terminais de pagamento (POS) e produtos de crédito comercial enfrentam três gargalos operacionais:
1. **Latência** na avaliação da capacidade financeira do cliente;
2. **Comunicação assíncrona e fragmentada** com a mesa de análise de risco;
3. **Interfaces digitais** sem suporte adequado à acessibilidade.

O POS-Intel padroniza o pipeline que conecta a ingestão de dados públicos, a pontuação determinística de risco, a automação de processos entre campo e matriz, e uma experiência de usuário universalmente acessível.

---

## 2. Visão Geral da Arquitetura
A arquitetura é subdividida em quatro pilares fundamentais vinculados à trilha de **Pagamentos & Finanças**:
* **Dados (APIs):** Consulta e ingestão de fontes públicas.
* **Motor Crédito e POS:** Execução do scoring determinístico de risco e recomendação.
* **Pipeline de Comunicação:** Transmissão de dados em tempo real entre campo e matriz.
* **UX (WCAG):** Interface acessível para operadores e clientes.

---

## 3. Subsistemas Principais

### 3.1. Camada de Ingestão de Dados Públicos
A plataforma DEVE consultar endpoints oficiais de dados abertos de forma síncrona após a identificação do comerciante (CNPJ/CPF):
* **Receita Federal (API CNPJ):** Obtém situação cadastral ativa, CNAE (código de atividade econômica), capital social e tempo de atividade.
* **Banco Central do Brasil (API SGS):** Ingere séries temporais de taxas médias de juros, índices de inadimplência setoriais e spreads.
* **Serviços de Dados do IBGE:** Obtém métricas de poder de compra regional e densidade comercial para calibração de risco geográfico.

### 3.2. Motor de Recomendação de Crédito e Terminais
O núcleo de decisão processa os parâmetros ingeridos para gerar três (3) saídas determinísticas:
1. Recomendação do modelo ideal de máquina POS baseada no volume estimado.
2. Limite teto de crédito pré-aprovado.
3. Estrutura de taxas para antecipação de recebíveis.

### 3.3. Pipeline de Comunicação Operacional
Para eliminar o ruído entre agentes de campo e a mesa de análise:
* Propostas submetidas em campo **DEVEM** disparar webhooks automatizados para o painel de controle central da matriz.
* Pendências documentais **DEVEM** ser resolvidas via payloads estruturados em vez de canais de mensagem não gerenciados.

### 3.4. Implementação de Acessibilidade (WCAG 2.1 Nível AA)
As interfaces de usuário **DEVEM** seguir rigorosamente os padrões:
* Semântica completa para leitores de tela (nós rotulados para ARIA).
* Perfis visuais de alto contraste (razão de contraste $\ge 4.5:1$).
* Entrada assistida por voz para operações de campo sem uso das mãos.

---

## 4. Fluxo Operacional (Especificação do MVP)

1. **INGESTÃO:** O agente digita ou dita o CNPJ do cliente.
2. **PROCESSA:** O backend consulta endpoints do Bacen/RFB/IBGE ($< 2000\text{ ms}$).
3. **AVALIA:** O motor retorna o perfil de risco, a máquina recomendada e o teto de crédito pré-aprovado.
4. **DESPACHA:** O agente submete a proposta; a matriz recebe um evento estruturado para emissão automatizada do contrato.