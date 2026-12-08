# 01. Fundamentos de Testes Não Funcionais (TNF).

> Notas de estudo sobre os conceitos essenciais, pilares arquiteturais, métricas e a relação com a norma **ISO/IEC 25010** aplicados à Qualidade de Software (QA).

---

## 1. Definição e Objetivo: O "Quê"? vs. O "Como"?

Enquanto os **Testes Funcionais** validam **o que** o sistema faz (regras de negócio, cálculos, fluxos de cadastro e telas), os **Testes Não Funcionais (TNF)** avaliam **como** o sistema se comporta sob diferentes condições de uso, infraestrutura, volume de dados e segurança.

Tendo em vista que, um software pode cumprir 100% de suas funcionalidades e, ainda assim, ser inutilizável na prática por ser lento, inseguro, confuso ou instável.

### Exemplo: Tranferência de pagamentos.
* **Visão Funcional:** Você informa a chave Pix do destinatário, digita o valor de R$ 100,00, confirma com a senha e o saldo é debitado da sua conta e creditado na conta de destino. A regra de negócio da transação funcionou.
* **Visão Não Funcional:** Você avalia se a transferência é concluída em menos de 3 segundos em horários de pico como o 5º dia útil (**desempenho**), se os dados bancários trafegam criptografados sem risco de interceptação (**segurança**), se o comprovante é legível e fácil de compartilhar por qualquer pessoa (**usabilidade/acessibilidade**) e se o sistema evita cobrança duplicada caso a internet oscile no exato segundo da confirmação (**confiabilidade**).

---

## 2. Comparativo: Teste Funcional vs. Teste Não Funcional

| Critério | Teste Funcional | Teste Não Funcional |
| :--- | :--- | :--- |
| **Pergunta-chave** | O sistema executa a função esperada? | Quão bem o sistema opera e responde? |
| **Foco principal** | Regras de negócio e requisitos do usuário | Arquitetura, infraestrutura, experiência e qualidade |
| **Tipo de resultado** | Binário (**Passou** ou **Falhou**) | Métricas e limiares (ex: `< 2s`, `99,9%` de uptime) |
| **Origem comum** | Histórias de usuário, casos de uso e protótipos | Norma ISO/IEC 25010, SLAs e expectativas implícitas |
| **Exemplos** | Login com senha válida, cálculo de frete no carrinho | Suportar 10.000 acessos simultâneos na Black Friday |

---

## 3. Os 5 Pilares Conceituais dos TNF:

Para aplicar Testes Não Funcionais com maturidade em projetos de QA, cinco conceitos fundamentais precisam ser considerados:

### 3.1. Requisitos Implícitos vs. Explícitos
Muitas vezes, os requisitos não funcionais não vêm escritos detalhadamente nas tarefas do time. O cliente raramente pede *"o sistema não pode vazar dados"* ou *"a tela deve abrir rápido"*, ele parte do princípio de que isso é obrigatório. Então, cabe ao QA questionar e tornar esses critérios explícitos durante o refinamento.

### 3.2. Foco em Métricas, Limites e SLAs (Quantificação)
Termos subjetivos como *"o sistema deve ser rápido"* não são testáveis. Nos TNF, cada expectativa precisa ser traduzida em números mensuráveis e acordos de nível de serviço (**SLAs**).

### 3.3. Avaliação de Degradação e Recuperação (Resiliência)
Além de medir o cenário ideal, os TNF investigam o comportamento do software quando ocorrem falhas: queda de rede, servidor indisponível ou picos repentinos de tráfego. O objetivo é garantir que o sistema falhe de forma controlada (sem corromper dados) e se recupere rapidamente.

### 3.4. Dependência de Ambiente e Massa de Dados Realista
Um teste funcional pode ser validado em um ambiente simples, com poucos registros cadastrados. Já os testes não funcionais especialmente desempenho e carga, exigem ambientes próximos ao de produção e bancos de dados populados para revelar gargalos reais.

### 3.5. Execução Contínua no Ciclo (Shift-Left Testing)
Deixar testes não funcionais apenas para a véspera do lançamento gera retrabalho caro. A abordagem **Shift-Left** antecipa essa visão: avaliar consultas lentas ao banco, contraste de acessibilidade e brechas de segurança desde as primeiras entregas.

---

## 4. A Norma ISO/IEC 25010 (SQuaRE)

A norma internacional **ISO/IEC 25010** define o modelo de qualidade de produto de software, dividindo a qualidade em **8 características principais** (cada uma com suas subcaracterísticas). Com exceção da *Adequação Funcional*, todas as demais guiam diretamente o escopo dos Testes Não Funcionais:

1. **Adequação Funcional:** Completude, correção e pertinência das funções (foco funcional).
2. **Eficiência de Desempenho:** Tempo de resposta, utilização de recursos (CPU/memória) e capacidade máxima.
3. **Compatibilidade:** Coexistência com outros softwares e interoperabilidade (integração entre sistemas/APIs).
4. **Usabilidade:** Facilidade de aprendizado, operabilidade, proteção contra erros do usuário e acessibilidade.
5. **Confiabilidade:** Maturidade, disponibilidade, tolerância a falhas e capacidade de recuperação.
6. **Segurança:** Confidencialidade, integridade, não repúdio, responsabilização e autenticidade.
7. **Manutenibilidade:** Modularidade, reusabilidade, analisabilidade, modificabilidade e testabilidade do código.
8. **Portabilidade:** Adaptabilidade a diferentes ambientes/dispositivos, facilidade de instalação e substituibilidade.

---

## 5. Glossário Rápido de Métricas

* **SLA (*Service Level Agreement*):** Acordo formal que define os níveis mínimos de serviço esperados.
* **Tempo de Resposta / Latência:** Tempo decorrido entre o envio de uma requisição pelo usuário e o recebimento da resposta do sistema.
* **Throughput (Vazão):** Quantidade de transações ou requisições que o sistema consegue processar por unidade de tempo.
* **MTBF (*Mean Time Between Failures*):** Tempo médio entre falhas, mede a confiabilidade contínua do sistema.
* **MTTR (*Mean Time To Recovery*):** Tempo médio necessário para restaurar o sistema após uma falha ou queda.

---

⬅️ [Voltar para o índice principal](../README.md)
