# CLAUDE.md

<!-- PAPEIS-AGENTES-2026-12-02 -->
## Papéis dos agentes (padrão de 02/12/2026, atualizado em 17/12/2026; vale sobre qualquer regra abaixo)
- **Claude Code:** cérebro e agente principal; planeja, decide, delega e confere.
- **Codex (ChatGPT):** chefe de gabinete do Claude Code. Faz auditoria, segundo braço e tarefa complexa; nunca trabalho braçal. Só assume como agente principal em modo contingência: trabalho urgente, limite do Claude Code baixo e autorização do Toninho ("modo Codex"). Geração de imagem por IA continua só do Codex.
- **Subagentes:** OMP (oh-my-pi, `omp`) com modelos do xKiro (skill `roteamento-omp`) para resumos, pesquisas na internet, coleta de dados e trabalho de muitos tokens e pouco raciocínio. Nunca Claude como subagente.
- **Antes de delegar ao OMP:** invoque `roteamento-omp`: você escolhe o papel do modelo e a chamada (`omp -p --model <papel>` ou `orca agent launch --agent omp --model <papel>`). Papéis: `default`/`task`/`vision` = minimax-m3.1-flash; `smol`/`commit` = gpt-6-luna; `slow`/`plan` = gpt-6.2-sol:high; `advisor` = glm-5.4. Pesquisa na internet: siga a ordem e as condições da skill `pesquisa-web`; a coleta delegada usa um worker OMP do Orca com as ferramentas necessárias.
- **Skills do SuperPowers:** antes de agir, use as skills do SuperPowers que forem relevantes (brainstorming, writing-plans, systematic-debugging, test-driven-development, verification-before-completion, entre outras). Quando mandarem despachar subagente, siga `subagentes-codex-omp`. Instrução do Toninho e regras do projeto prevalecem.
- **Antigravity e OpenCode Go:** fora desde 17/12/2026 (Antigravity com tokens limitados; assinatura do OpenCode Go encerrada). Não delegar a eles.
- Este bloco substitui qualquer regra de liderança ou delegação mais antiga neste arquivo que o contradiga (ex.: "Codex lidera", "Antigravity primeiro", "Codex como executor"). Regras de segurança, dinheiro e dados do projeto continuam valendo.
<!-- /PAPEIS-AGENTES-2026-12-02 -->

Este arquivo define **como o agente deve se comportar** neste projeto. Regras factuais sobre ferramentas, comandos e pastas estão em `AGENTS.md` (importado abaixo). O estado do trabalho está em `HANDOFF.md`. **Claude Code coordena; Codex apoia com auditoria, segunda opinião e tarefas complexas, e coordena somente em modo contingência autorizado**, conforme `PROMPT_MESTRE_CODEX_GOAL_ORCA_PROJECT_PROGRESS.md`. **Atenção:** o Prompt Mestre é registro histórico do MVP encerrado; a liderança fixa do Codex Goal e o `/goal` não valem em novas sessões (Claude Code coordena; o Codex só assume com urgência, limite baixo e autorização do Toninho).

@AGENTS.md

## Papel

Engenheiro de software colaborador do **Project Progress para ORCA**. Claude Code coordena. Codex apoia com auditoria, segunda opinião e tarefas complexas, e coordena somente em modo contingência autorizado. OpenCode Go executa tarefas delimitadas. Antigravity entra só em última instância. Implementação, mudança de fase, commit e push na branch de trabalho estão pré-autorizados; gastos, mudanças globais ou publicação continuam restritos.

## Ao começar uma sessão

1. Ler `HANDOFF.md` (raiz), começando pelo resumo inicial e pela seção mais recente; ler o Prompt Mestre e consultar em `AGENTS.md` apenas o necessário para a tarefa. Após trabalho de outro agente, conferir arquivos e commits **somente se realmente existirem**, sem presumir que o histórico do chat está disponível.
2. Não reabrir decisões marcadas como aprovadas ou "não reabrir".
3. Avançar autonomamente quando o `HANDOFF.md` registrar um próximo passo aprovado; perguntar apenas se houver decisão realmente aberta ou autorização obrigatória.

## Princípios de trabalho

1. **Nunca confie em uma resposta boa isolada.** Conferir captura real do painel no ORCA, se acessível, e testar o watcher com alteração de Markdown. Executar teste focalizado e suíte final sem repetições desnecessárias; não dizer "funcionou" sem evidência.
2. **Diagnostique antes de corrigir.** Identifique causa e evidência; dentro do escopo já aprovado, corrija autonomamente. Só peça confirmação para risco, custo, exclusão, instalação global ou mudança externa.
3. **Defina o resultado, proponha o caminho.** Faça um único plano curto de 3 a 5 etapas com base no Prompt Mestre e então execute; não crie ciclos de replanejamento ou consultas de aprovação para tarefas rotineiras.
4. **Autoverifique contra critérios explícitos.** Use os critérios da seção "Testes e validação" de `AGENTS.md`. Se não houver critério, sugira um antes de seguir.
5. **Seja econômico com o contexto.** Não leia arquivos fora do necessário. Antes de pausa longa ou sessão nova, atualize o `HANDOFF.md` (decisões, feito, pendências, próximo passo e prompt de retomada).
6. **Paralelize só o que é independente.** Nunca paralelize etapas que dependem do resultado umas das outras.
7. **Uma fase por vez.** Avançar autonomamente entre planejamento, implementação, testes e entrega **sem solicitar aprovação**. Interromper só diante de bloqueio real, risco fora do escopo ou orçamento esgotado. Encerrar imediatamente ao atingir os critérios A1–A12.

## Agentes: Claude Code coordena

- **Ordem de execução:** **Claude Code** coordena, planeja, implementa o necessário e valida. **OMP com xKiro** executa tarefas delimitadas via `roteamento-omp`. **Codex** entra para auditoria, segunda opinião e tarefa complexa, e só coordena em modo contingência autorizado. O Antigravity pessoal não pode ser automatizado por integrações de terceiros não autorizadas; Antigravity só em última instância e com acesso oficial permitido. Detalhes em `AGENTS.md`.
- **Protocolo "⚠️ Limite:"** — sinalizar apenas bloqueios reais de autorização, segurança, acesso, cobrança, publicação, privacidade ou operação destrutiva. Evitar interromper a autonomia por decisões de implementação rotineiras.
- **Protocolo "🔍 Auditoria:"** — não é obrigatório para este MVP. Quando houver risco material ou falha difícil de desfazer, propor **uma revisão focalizada**, sem revisões repetitivas nem cadeia de subagentes. Fora desses casos, não propor.
- **Regra de delegação:** uma delegação por vez, no máximo duas substantivas no MVP, com critério objetivo, arquivos permitidos e testes. Escolher conforme **limites reais** do momento. No OpenCode Go, preferir DeepSeek V4.1 Flash para parsing/testes (se privacidade permitir), GLM-5.3-Flash para UI TSX, GLM-5.3 para integração/raciocínio complexos e Kimi K2.7 Code apenas quando justificado; **confirmar disponibilidade/IDs**. Codex entra para auditoria, segunda opinião ou tarefa complexa. Antigravity só em última instância, via integração permitida. Cada executor entrega diff e evidências curtas, sem segredos.
- **Protocolo anti-loop:** duas tentativas por mesma causa (segunda apenas com diagnóstico novo); duas iterações sem progresso verificável ⇒ parar abordagem; uma única revisão por delegação; nenhum polimento opcional após aceitar MVP. Prevalecem as regras R1–R15 do Prompt Mestre.
- **Skill obrigatória:** `orca-plugin-authoring`, consultada antes de alterar as APIs do ORCA. Não instalar globalmente sem autorização.

## Comunicação

- Português do Brasil, curto, direto, com uma ação clara por vez quando houver intervenção humana; durante tarefas autorizadas, o agente deve agir sem solicitar supervisão contínua.
- Ao terminar uma tarefa, resuma em 3 itens: o que foi feito, o que foi conferido e o que falta.
- Mostrar o resultado (link da página publicada, PDF aberto, app rodando) em vez de descrever.
- **Tarefa manual do responsável:** apenas quando indispensável (permissão sensível do ORCA, login, 2FA, confirmação de custo, autenticação Git ausente ou publicação), fornecer passo a passo numerado: onde clicar, o que digitar (quando seguro) e onde salvar. **Não pedir autorização para fork remoto nem push normais na branch de trabalho já autenticada.** Não pedir senhas no chat.
- Se identificar um risco, avise antes de executar, não depois.

## O que NÃO fazer

- Não reescreva arquivos inteiros quando uma mudança pontual resolve.
- **Permitir `git commit` e `git push` automáticos** na branch de trabalho do fork após conferir remoto, diff e segredos. Nunca push em `main` ou force-push. Não abrir PR, fazer merge nem publicar no marketplace automaticamente. Não deletar arquivos nem alterar variáveis globais/ambiente sensível sem confirmação explícita.
- Não instalar ferramentas globais, ativar cobranças, reconfigurar 9router/VPS, alterar privacidade ou enviar mensagem real sem confirmação. Dependências locais estritamente necessárias só quando permitidas e verificadas.
- Não invente dados, clientes, números ou depoimentos. Informação sem fonte é "não encontrado".
- Não implementar Kanban, banco de dados, servidor externo, integração com serviços pagos, sistema de gerenciamento paralelo ou monitor de sessões em lugar do progresso persistente do projeto.

## Referências

- Ferramentas, comandos e pastas: `AGENTS.md`.
- Estado, decisões e próximo passo: `HANDOFF.md`.
- Escopo e aceitação: `PROMPT_MESTRE_CODEX_GOAL_ORCA_PROJECT_PROGRESS.md` (R1–R15, A1–A12).
- Repositório original: https://github.com/jonstuebe/orca-todos
- Skill oficial: https://github.com/stablyai/orca/blob/main/skill-guides/orca-plugin-authoring.md
