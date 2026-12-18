# GuardiAI — Especialista em AppSec e Extensão de Segurança Personalizada

Projeto prático do bootcamp da DIO focado em configuração de agente/assistente de segurança, fundamentos de AppSec e extensão de segurança personalizada.

## Escopo do Desafio
- **Agente e ambiente:** Conhecendo o DIO Agent, instalação do Hermes e exploração inicial do projeto.
- **Especialização AppSec:** Construção do GuardiAI focado em análise de segurança de aplicações.
- **Extensão personalizada:** Criação de extensão de segurança e injeção de fundamentos de segurança.

## Estrutura do Repositório
- `prompts/guardiai_system.md`: diretriz de sistema e critérios de triagem do GuardiAI.
- `checks/appsec_checklist.json`: lista de verificações AppSec para revisão de código e configuração.
- `scripts/triage_check.py`: verificação local simples de padrões sensíveis (sem chamadas externas nem segredos reais).
- `.gitignore`: exclusão de logs, ambientes virtuais, caches e variáveis locais.

## Diretrizes de Segurança Aplicadas
- **Triagem de vulnerabilidades:** priorização por impacto e explorabilidade, evitando falsos positivos sem evidência de código/fluxo.
- **Prevenção de vazamentos:** ausência de tokens, chaves de API, credenciais ou dados reais de clientes no repositório.
- **Revisão humana:** toda sugestão de correção passa por validação de regressão e testes.
