# 🛡️ 05. Confiabilidade (Reliability)

> Notas de estudo sobre a característica de **Confiabilidade** da norma **ISO/IEC 25010**, suas subcaracterísticas (Maturidade, Disponibilidade, Recuperabilidade e Tolerância a Falhas) e estratégias de validação em Qualidade de Software (QA).

---

## 1. Definição e Objetivo:

A **Confiabilidade** (*Reliability*) mede a capacidade de um sistema ou componente desempenhar suas funções especificadas sob condições determinadas durante um período de tempo definido. Na prática, ela responde à pergunta:

> *"O software entrega o que promete de forma constante e previsível, sem quebrar no meio do caminho?"*

Para validar essa característica na engenharia de qualidade, avaliamos o comportamento do sistema diante de falhas, uso contínuo e quedas de infraestrutura.

---

## 2. Subcaracterísticas da Confiabilidade (ISO/IEC 25010)

| Subcaracterística | Conceito Técnico | Exemplo Prático em Software |
| :--- | :--- | :--- |
| **Maturidade** (*Maturity*) | Grau em que um sistema atende às necessidades de confiabilidade em operação normal, operando sem falhas inesperadas ao longo do tempo. | Um sistema de **PDV (ponto de venda) de supermercado** que permanece aberto 16 horas por dia, registrando milhares de itens sem travamentos, vazamento de memória (*memory leak*) ou lentidão progressiva. |
| **Disponibilidade** (*Availability*) | Grau em que um sistema está operacional e acessível quando necessário para uso, medida em percentuais de uptime (ex.: 99,9%). | Um **internet banking** acessível 24/7, mesmo durante atualizações de versão, o cliente consulta o saldo e faz transferências sem ver tela de "sistema em manutenção". |
| **Recuperabilidade** (*Recoverability*) | Grau em que, no caso de uma interrupção ou falha, o sistema consegue recuperar os dados diretamente afetados e restabelecer o estado desejado. | Um **editor de documentos na nuvem** (como o Google Docs), se a conexão cair ou o navegador fechar repentinamente durante a digitação, ao reabrir a página o texto está salvo e a sessão restaurada sem corromper o arquivo. |
| **Tolerância a Falhas** (*Fault Tolerance*) | Capacidade do software continuar operando conforme pretendido mesmo na presença de defeitos de hardware ou software. | Um **aplicativo de mapas** que continua guiando a rota utilizando o GPS offline quando o sinal de dados móveis (4G/5G) cai no trajeto. |

---

## 3. Conceitos e exemplos das Subcaracterísticas:

Para ilustrar como cada subcaracterística atua na prática, utilizamos o ecossistema de um **site de e-commerce** (`api.ecommerce.com`) operado por um **Usuário**.

### 3.1. Maturidade (*Maturity*):

* **Conceito:** Avalia o grau em que o software consegue **operar em condições normais sem apresentar falhas inesperadas ao longo do tempo**. Enquanto a Recuperabilidade olha para *o que acontece depois que o servidor cai*, a Maturidade avalia *quanto tempo o software aguenta trabalhar continuamente sem cair ou degradar por defeitos internos*.
* **No cenário do site de e-commerce (`api.ecommerce.com`):** Imagine que o Usuário passa o expediente inteiro cadastrando e consultando produtos (`GET`, `POST`, `PUT`, `DELETE`) no site de e-commerce.
  * **Sem maturidade:** Após 6 horas seguidas de uso normal, o servidor da API começa a ficar lento e fecha sozinho com erro `500 Internal Server Error` porque a aplicação não liberava memória RAM ou deixava conexões abertas no banco de dados a cada requisição.
  * **Com maturidade:** O sistema opera durante semanas ou meses recebendo o fluxo diário esperado de requisições sem falhas internas, travamentos ou necessidade de reinicialização manual.

* **Exemplos do dia a dia em softwares:**
  * **Aplicativos de Transporte ou Entrega (ex.: iFood / Uber):** O aplicativo do entregador ou motorista fica aberto por 10 a 12 horas ininterruptas recebendo atualizações de GPS e notificações de pedidos sem travar ou fechar sozinho.
  * **Sistemas de Caixa (PDV) de Farmácia ou Mercado:** O software registra vendas continuamente do momento em que a loja abre até fechar, sem apresentar erros aleatórios no leitor de código de barras ou na emissão de cupom fiscal.

---

### 3.2. Disponibilidade (*Availability*):

* **Conceito:** Mede o grau em que o sistema está **operacional, acessível e pronto para uso** no momento em que o usuário precisa dele. Está diretamente ligada à relação entre o tempo em que o sistema fica no ar (*uptime*) e o tempo fora do ar (*downtime*).
* **No cenário do site de e-commerce (`api.ecommerce.com`):** Imagine que o site de e-commerce precisa publicar uma atualização de código às 14h de uma terça-feira, ou que um dos servidores na nuvem sofre uma falha.
  * **Sem disponibilidade:** Quando o Usuário tenta acessar `/produto/{id}`, recebe uma mensagem de *"Site em manutenção, volte mais tarde"* ou erro "*503 Service Unavailable*". O sistema não está acessível quando ele precisa trabalhar.
  * **Com disponibilidade:** A arquitetura do site de e-commerce possui redundância (mais de um servidor rodando a API) e um balanceador de carga. Se um servidor cai ou entra em atualização, o tráfego é desviado automaticamente para o servidor saudável, e o Usuário continua acessando `/produto/{id}` sem perceber nenhuma interrupção.

* **Exemplos do dia a dia em softwares:**
  * **Pix (Sistema de Pagamentos Instantâneos):** Precisa estar acessível 24 horas por dia, 7 dias por semana, inclusive de madrugada, feriados e finais de semana.
  * **Plataformas de Streaming (ex.: Netflix / YouTube):** Mesmo quando milhões de pessoas acessam ao mesmo tempo ou quando a empresa atualiza recursos na interface, o serviço permanece no ar sem janelas de indisponibilidade.

---

### 3.3. Recuperabilidade (*Recoverability*):

* **Conceito:** Avalia a capacidade do sistema de **preservar dados diretamente afetados e restabelecer seu estado normal** após uma interrupção brusca ou falha crítica de infraestrutura.
* **No cenário do site de e-commerce (`api.ecommerce.com`):** O Usuário preenche os dados de um produto no site de e-commerce e o servidor da API sofre uma queda brusca no meio da transação. O objetivo do teste não funcional é validar se os dados parciais informados foram preservados ou revertidos com segurança após a falha de infraestrutura, sem corromper o cadastro.

---

## 4. Como o QA Valida a Confiabilidade na Prática?

| Subcaracterística | Pergunta-chave do QA | Técnicas e Testes Aplicados |
| :--- | :--- | :--- |
| **Maturidade** | *"O sistema aguenta trabalhar na rotina normal sem quebrar sozinho?"* | **Testes de Resistência (*Soak Testing*):** Enviar requisições contínuas por 24h, 48h ou 72h para monitorar consumo de memória, CPU, *memory leaks* e conexões abertas no banco. |
| **Disponibilidade** | *"O sistema está no ar e acessível agora que o usuário clicou?"* | **Validação de SLAs e *Failover*:** Conferir métricas de *uptime* (ex.: `99,9%` permite no máximo ~43 min de queda/mês), testar troca automática de servidores e monitorar endpoints de *Health Check* (`/health`). |
| **Recuperabilidade** | *"Se a infraestrutura cair agora, os dados e o estado voltam intactos?"* | **Testes de *Backup/Restore* e *Chaos Engineering*:** Derrubar propositalmente o banco de dados durante uma operação para validar mecanismos de *rollback* e integridade na retomada. |

---

⬅️ [Voltar para o índice principal](../README.md)
