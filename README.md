# 📚 Estudos em Testes Não Funcionais (Non-Functional Testing)

> Repositório dedicado à documentação dos meus estudos, resumos teóricos, exemplos do dia a dia e práticas laboratoriais sobre **Testes Não Funcionais**, fundamentados nas características de qualidade da norma **ISO/IEC 25010**.

## 📝 Objetivo do Repositório:

Enquanto os testes funcionais validam **o que** o sistema faz (regras de negócio), os testes não funcionais avaliam **como** o sistema se comporta sob diferentes condições de uso, carga, segurança, infraestrutura, etc.

Este espaço serve como uma base de conhecimento para consolidar conceitos essenciais de Qualidade de Software (QA), incluindo:
* Análise de requisitos implícitos e explícitos;
* Definição de métricas, limiares e SLAs (Service Level Agreements);
* Avaliação de resiliência, degradação e recuperação de falhas;
* Aplicação de testes desde as etapas iniciais do desenvolvimento (*Shift-Left Testing*).

---
## 🔖 Mapa de Estudos (Baseado na ISO/IEC 25010)

Abaixo está o acompanhamento dos temas estudados e documentados neste repositório:

| Categoria (ISO 25010) | Subcaracterísticas Principais | Status | Documentação |
| :--- | :--- | :---: | :--- |
| **01. Fundamentos de TNF** | Conceitos gerais, Diferença Funcional vs. Não Funcional, SLAs | ✅ Concluído | [Acessar notas](./01-fundamentos/README.md) |
| **02. Eficiência de Desempenho** | Carga, Estresse, Pico (*Spike*), Resistência (*Soak*), Escalabilidade | 🔄 Em andamento | [Acessar notas](./02-desempenho/README.md) |
| **03. Segurança** | Confidencialidade, Integridade, Autenticação, OWASP Top 10 | 🔄 Em andamento | [Acessar notas](./03-seguranca/README.md) |
| **04. Usabilidade e Acessibilidade** | Operabilidade, Proteção contra erros, Diretrizes WCAG | 🔄 Em andamento | [Acessar notas](./04-usabilidade-acessibilidade/README.md) |
| **05. Confiabilidade** | Maturidade, Disponibilidade, Tolerância a falhas, Recuperabilidade | 🔄 Em andamento | [Acessar notas](./05-confiabilidade/README.md) |
| **06. Compatibilidade e Portabilidade** | Interoperabilidade, Coexistência, Adaptabilidade entre dispositivos | 🔄 Em andamento | [Acessar notas](./06-compatibilidade-portabilidade/README.md) |


## 📂 Estrutura do Repositório:

```text
estudos-testes-nao-funcionais-qa/
├── 01-fundamentos/                  # Conceitos base, ISO 25010 e métricas
├── 02-desempenho/                   # Resumos e cenários de Carga, Estresse e Pico
├── 03-seguranca/                    # Conceitos de segurança aplicados a QA
├── 04-usabilidade-acessibilidade/   # Heurísticas e checklists de acessibilidade
├── 05-confiabilidade/               # Resiliência e recuperação de falhas
├── 06-compatibilidade-portabilidade/# Testes cross-browser e multiplataforma
├── praticas-e-ferramentas/          # Planos de teste (JMeter, k6, Lighthouse, etc.)
└── README.md                        # Visão geral do projeto
