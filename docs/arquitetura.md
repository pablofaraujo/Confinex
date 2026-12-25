# Arquitetura do ecossistema CFAgro

Atualizado em 2026-07-23.

## Apps e navegação

- **index.html** — Visão Geral e página inicial. Mostra quatro KPIs na ordem: total de cabeças, confinadas, Fazenda Ametista e Parceria Ricardo. A seção "Áreas do ecossistema" detalha cabeças e arrobas descobertas por confinamento, sexo do rebanho da Ametista quando disponível e bois ativos de Ricardo.
- **confinex.html** — shell do Confinex: carrega o Design System e a navegação compartilhada, define `window.CONFINEX_SHEETS_API_URL` (Apps Script) e inicia `confinex-app.mobile.js`, pacote autocontido com React 19 e alvo Safari 14. O boot só é considerado concluído quando `#root` recebe a interface. Se a primeira carga do pacote demorar ou falhar, o shell tenta automaticamente uma cópia com endereço novo e impede duas montagens do React; o aviso terminal aparece apenas depois da recuperação falhar. Supabase e `cfagro-core.js` são carregados depois do evento `load`, sem bloquear a primeira pintura no Safari/iPhone. `confinex-app.latest.js` permanece como bundle legível de manutenção.
- **bb.html** — Boi Balança: simulador pré-compra + lotes + contas a pagar/receber + pendências GTA/NF.
- **abate.html** — Abate: cabeçalho por abate (`abates`: data, frigorífico, origem, romaneio, GTA) + romaneio animal a animal (`abate_animais`) com leitura OCR do romaneio do frigorífico (`aprovarFolha`). Não está no design system compartilhado (sem sidebar).
- **bgi.html** — BGI operacional: exposição por lote, travas, encerramento, rolagem, cotações e basis. É uma área distinta do **Portfolio B3**, que abre o app externo CFAgro na mesma janela. O BGI não repete o botão do portfólio dentro da própria página.
- **painel.html** — Painel Vivo: KPIs, exposição BGI, posições B3 (hedge × especulação), estoque, pendências, acertos, fluxo de caixa com Chart.js.
- **ops.html** — Ops: heartbeats (`ecossistema_status`, vivo se ≤10 min), inventário (`ecossistema_inventario`), "Ponte VPS" — fila `vps_briefings` (`pendente` → `executando` → `concluido` ou `erro`) consumida por um Claude Code rodando na VPS via cron (~5 min). O executor versionado em `infra/ponte/ponte_confinex.sh` carrega o ambiente completo, preserva o relatório final em spool antes de atualizar a fila e repete somente essa finalização quando o REST fica indisponível.
- **central.html** — versão legada da Central (3 cards). Ficou para trás no commit `fc9b66c`.
- **painel-boi-gordo.html** — Painel Boi Gordo: KPIs de mercado (arroba CEPEA/B3, bezerro, relação de troca, exportação), curva futura BGI com gráfico Chart.js, manchetes e contexto. Sem Supabase/login. Um bloco JSON embutido mantém o último fallback; a abertura busca `dados/painel-boi-gordo.json` sem cache e redesenha todos os quadros, não apenas o horário.
- **crm.html** — CRM de Gado: resumo de contatos, ofertas abertas/incompletas, negociações e próximas ações. Permite cadastrar uma oferta recebida, inclusive incompleta, sem criar compra, venda, lote ou comunicação externa.
- **financeiro.html** — visão autenticada de `fluxo_caixa`, `emprestimos`, `promissorias`, `transacoes_banco` e propostas do staging. Separa previsto/realizado e a pagar/receber, calcula saldos parciais, reúne vencimentos, dívidas e renegociações já representáveis nas fontes e deriva lembretes para 30 dias. A única decisão preparada usa uma RPC de lista fechada para confirmar ou rejeitar uma sugestão; ela não executa pagamentos, baixas, renegociações nem conciliação operacional.
- **pendencias.html** — agregador autenticado e somente leitura de itens abertos em `operation_drafts`, `pending_actions` e `pendencias_documentos`; também cruza `operacoes` com `confinex_avaliacoes`/`confinex_estimativas` para apontar negócios de confinamento sem planejamento de rentabilidade salvo. Encaminha correções para Revisões ou o planejamento para o Confinex.
- **eventos.html** — histórico autenticado e somente leitura de `eventos`, com filtros e projeção humana que omite JSON e identificadores técnicos.
- **fazenda-ametista.html** — ledger de entradas/saídas e consulta do último inventário físico por local/categoria. A tela mantém contagem física e saldo pelo histórico separados e lê vendas interunidades sem misturar as apurações.
- **Acompanhamento** — `confinamento.html` consolida em modo somente leitura entradas, cabeças, eventos recentes e custos por lote. O contrato puro de eventos (incluindo consumo, pesagem, morte, transferência, cobrança e fechamento) fica em `js/confinex-acompanhamento.mjs`; não há migração nem escrita operacional nessa camada.

Padrão: cabeçalho azul-marinho com marca Confinex e sidebar branca no desktop; no celular, a navegação vira uma faixa horizontal rolável. O botão legado "⌂ Central" fica oculto quando o shell está ativo. Favicon `confinex-logo.jpg`.

**Shell compartilhado** (`js/cfagro-shell.js`): injeta cabeçalho e navegação com links absolutos (inclusive para o repo externo `boi-gordo-portfolio`) e é carregado com `design/tokens.css`/`design/components.css` por todos os módulos ativos. O Portfólio B3 navega na mesma janela e se identifica como item ativo no repositório externo; somente Datamars Livestock, AgroNota e Portal do Produtor IMA/SIDAGRO abrem nova aba, por serem ferramentas externas independentes. Atualizar e Sair ficam centralizados na Visão Geral e não se repetem nos módulos. Em produção usa a base canônica do GitHub Pages; em localhost resolve links contra o servidor local, permitindo auditoria antes do deploy. `ops.html` mantém o client Supabase local, porém não redefine mais tokens nem componentes visuais.

## Diagnóstico local antes da normalização

`tools/catalogo_chaves.py` concentra contagens e comparação tipada em funções
puras. `tools/perfilar_chaves_fontes.py` adapta XLSX, CSV/TSV e snapshots JSON
locais por manifesto explícito. Mede unicidade na amostra, chaves compostas,
referências ausentes e cardinalidade observada, sem inferir vínculos por nomes
parecidos. Fórmulas usam apenas valores armazenados, com aviso de cache ausente.
Os arquivos são conferidos por SHA-256 antes/depois; relatórios ficam somente
em diretório privado ou temporário. Não há rede, importação, migração, chamada
ao Supabase, criação de PK/FK ou alteração dos módulos operacionais.

O contrato e o roteiro incremental dos cinco processos estão em
`docs/catalogo-chaves-fontes.md`. A análise não certifica o esquema vivo nem
substitui revisão de domínio; seu papel é preparar propostas pequenas e
reversíveis antes de implementar a normalização.

## Backend Supabase

URL `https://fkmdzwjmjlmxqotznvgq.supabase.co`, chave publicável hardcoded em cada página (RLS protege; rotação exige editar N arquivos). Auth `signInWithPassword`, sessão persistida. A interface aceita email ou alias de login; o cliente converte o alias para a conta de email correspondente antes da autenticação, sem elevar o papel `authenticated`.

Tabelas/views por app:

- **prévia Wey→B3 (ciclo 1, desativada)**: `tools/planejar_atualizacao_b3.py` cruza offline snapshot privado e mensagens normalizadas para produzir somente pistas revisáveis. A ponte autoriza GET das duas tabelas; `alocacoes_hedge` usa no recorte seis campos reais (`id`, vínculos de posição/operação, quantidade, resultado creditado e criação), sem `updated_at`. A coleta foi homologada em memória com duas fotografias iguais do recorte declarado, prova não atômica nem global. O adaptador SQLite experimental e opt-in `tools/ler_cache_wey_b3.py` seleciona uma conversa privada exata e uma janela limitada com fuso explícito, normalizada para UTC, no cache do Wey, sempre com cobertura histórica parcial, e reutiliza o normalizador e o planejador sem criar fila. A leitura e a prévia foram homologadas em RAM com repetição determinística e origem de teste sintética; não produziram vínculo seguro. Marcador técnico de anexo exige igualdade exata e tipo de mídia compatível; texto humano e legenda válida são preservados, enquanto anexo sem texto gera somente contagem sanitizada, sem OCR. Sugestões por semelhança sem referência B3 canônica permanecem adiadas. O banco de entrada segue política exclusiva de fonte privada somente leitura; manifesto e relatório continuam recusados sob qualquer ancestral Git. O adaptador não integra runtime, modelo, mensagens, serviço ou executor e não é instalado na VPS por este ciclo. Nenhum teste de leitura ativa esses componentes. Não é migração ou autorização de escrita; uma futura mutação exigirá confirmação explícita, RPC transacional e recibo idempotente. O Portfólio externo preserva seu autosave serial/CAS já publicado, que não deve ser confundido com as escritas sequenciais do `bgi.html` legado.
- **bb**: `operacoes` (`tipo_negocio='boi_balanca'`), `compras` (`prazo_dias`, `data_pagamento`, `pago`), `vendas` (`prazo_recebimento` = **data prevista** de recebimento, `recebido`, `funrural`, + `outros_custos`/`custos_obs` desde jul/2026), `negocios_boi_balanca` (desde jul/2026: previsão pré-lote — `status` previsto/confirmado/cancelado, campos do simulador + `operacao_id`/`confirmado_em` quando confirmado), `pendencias_documentos`, `contatos`. Pendências documentais aparecem somente em `aguardando_vendedor` e continuam visíveis depois que o negócio é abatido, liquidado ou encerrado, com aviso específico. Só deixam a cobrança quando o documento é recebido ou quando o usuário o dispensa explicitamente; o registro histórico permanece na base.
- **recuperação textual Wey, opt-in e inativa**: `tools/recuperar_textos_mesa.py` preserva, em ordem determinística, o corpus humano limitado de uma conversa e janela explícitas. A autoria decorre somente do `from_me` estrito; termos informais e literais fornecidos são realces para revisão, nunca confirmação ou vínculo. O modo próprio do coletor ignora a ponte B3, dispensa origem Telegram e produz somente relatório privado. Ele não está ligado ao Juan, a hook, modelo, fila, serviço ou runtime.

- **adaptador Juan→mesa (preparado, não ativado)**: o mesmo hook de continuidade pode acionar `tools/recuperar_mesa_juan.py` como segunda fonte, sem novo serviço ou fila. O JavaScript faz apenas um pré-filtro fechado e repassa o envelope Telegram autenticado; o Python compara remetente, chat, tipo, tópico, conta e chaves de rota com uma única regra privada antes de abrir o cache. Alias e identidade são autorizações separadas: texto citado nunca libera acesso. A saída limita-se a 16 trechos e 24 kB, reserva metade da capacidade para mensagens mais recentes, inclui realces e vizinhas e mantém autoria, intervalos e omissões. Nada disso associa posição B3, consulta persistência, envia mensagem ou escreve. O patch v2 e a prova isolada de modelo são artefatos separados; implantação e ativação continuam pendentes.

- **bgi**: `v_exposicao_hedge`, `posicoes_hedge` (`referencia_bolsa` no formato humano `B3-AA-NNN`) + `referencias_bolsa_contadores` (contador anual interno e protegido) + `alocacoes_hedge` com `resultado_creditado` rateado; `cotacoes_bgi` (contrato ou `FISICO`; basis = físico − futuro). A migração `202608210001_b3_referencias_sequenciais.sql` foi aplicada em 21/08/2026. O Portfólio mostra a referência e a data de entrada sem exigir edição, e o Wey pode usar o código B3 como chave exata na leitura privada do WhatsApp.
- **painel**: as anteriores + `v_estoque_atual`, `acertos`, `fluxo_caixa`; `posicoes_hedge.categoria` distingue hedge × `especulacao`; filtro `.or('status.in.(aberta,rolada),origem.eq.bgi-portfolio')` importa posições do app bgi-portfolio.
- **ops**: `ecossistema_inventario`, `ecossistema_status`, `vps_briefings`.
- **revisões/promoções**: `operation_drafts` e `pending_actions` guardam rascunhos e ordens auditáveis; `revisoes.html` prepara a promoção e `tools/promocao_operacional.py` executa a gravação em `compras`, `vendas`, `pesagens_caderno` ou `abates` somente após confirmação `PROMOVER <id>`. Antes do insert, a pendência é assumida por compare-and-set (`em_execucao`), impedindo dois workers; falhas posteriores ao insert preservam o ID operacional em `erro_pos_gravacao` e exigem reconciliação, nunca repetição automática. `tools/reconciliar_compras_telegram.py` transforma auditorias do Juan em backlog de triagem separado pelo nome do grupo: elimina ocorrências repetidas por conversa, não leva trechos técnicos brutos para a interface, marca dados não confirmados como pendentes e usa UUID determinístico para impedir nova inserção do mesmo candidato. Sem `--executar --limite N`, apenas mostra o plano; com execução, a única tabela permitida é `operation_drafts`.
- **idempotência de compras aplicada e executor implantado**: `supabase/migrations/202607250001_compras_idempotencia.sql` adicionou `compras.idempotency_key` nula e índice único parcial. A conferência antes/depois preservou compras, RLS, políticas e permissões. O cliente e o executor foram implantados na VPS após backup e testes simulados; uma prévia real confirmou zero escrita e não expôs o registro comercial. O cliente reconcilia timeout pela chave, retorna `duplicate` para os mesmos dados, rejeita a mesma chave com dados diferentes e não repete envio incerto. O contrato e a homologação estão em [`docs/idempotencia-compras.md`](idempotencia-compras.md).
- **CRM e ofertas (aplicado em 15/08/2026)**: `ofertas_gado` preserva inclusive ofertas incompletas e deduplica canal/conversa/mensagem; `negociacoes_gado` mantém o funil e o resultado; `interacoes_crm` forma o histórico por contato; `crm_followups` guarda próximas ações internas. Todas usam RLS, não concedem exclusão ou truncamento e não possuem gatilho de promoção operacional. `tools/ofertas_gado.py` é simulação por padrão, lista as cinco perguntas operacionais ausentes e só grava no CRM com `--executar` e identidade completa da mensagem; nunca envia WhatsApp ou Telegram.
- **Fazenda e Confinamento interunidades (aplicada em 14/08/2026)**: `negocios_fazenda` registra a venda econômica, `fazenda_ametista` registra a saída física e `compras` registra a aquisição da operação de destino. `movimentacoes_interunidades` exige consistência entre as três faces antes da confirmação. `compras_componentes` detalha uma compra agregada sem duplicar seus totais; `operacao_participantes` mantém papéis explícitos e limita participações econômicas a 100%. A implantação foi estrutural, sem registros, com RLS e permissões conferidas. Consulte [`docs/interunidades.md`](interunidades.md).
- **Inventários da Fazenda**: `inventarios_fazenda` registra uma fotografia física por unidade, data, local e categoria. O peso total é gerado por cabeças × peso médio. A estrutura não altera `fazenda_ametista`, negócios ou interunidades; a view `v_inventarios_fazenda_resumo` entrega os totais da data. A ferramenta de registro é idempotente e bloqueia lotes parciais ou divergentes. Consulte [`docs/inventarios-fazenda.md`](inventarios-fazenda.md).
- **Resumo e operação dos confinamentos**: `confinados.html` é a visão executiva transversal e `confinamento.html` é o detalhamento operacional. O saldo ativo usa entradas quando existem e, enquanto a entrada não foi lançada, sinaliza e usa a quantidade comprada; abates parciais registrados são descontados. Todo negócio não cancelado sem estimativa Confinex válida aparece como planejamento de rentabilidade pendente, inclusive se já estiver abatido, para preservar a cobrança do comparativo planejado × executado. `confinamento_contatos` associa os responsáveis por papel e `ressarcimentos_operacionais` registra GTA, vacina, transporte ou outro valor adiantado a recuperar ou descontar no acerto. Posições encerradas e especulação ficam fora do resumo de cobertura dos lotes ativos.
- **Conciliação corriqueira pelo WhatsApp**: o timer diário da VPS gera, em área privada, dúvidas para cada abate recente sem acerto final. O gerador consulta apenas `abates`, `acertos`, `operacoes`, `confinamentos`, `confinamento_contatos` e `contatos`; o orquestrador usa telefone ou nome para encontrar a conversa WACLI e pontua mensagens, nomes de anexos, quantidade, data, relatório, romaneio e acerto. O resultado é evidência candidata para revisão. A rotina não envia mensagens, não grava no Supabase e nunca marca recebimento ou encerra pendência apenas por semelhança textual.
- **contratos em pré-análise, sem automação externa**: `tools/contratos_workflow.py`, instalado também como skill do Wey depois de backup e testes fictícios, calcula SHA-256, detecta repetição, compara campos do documento com o negócio e os termos aprovados, propõe organização privada no Drive e classifica riscos/Finpec. A saída é sempre dry-run; envio, assinatura, gov.br, garantia e qualquer escrita externa permanecem bloqueados. Consulte [`docs/contratos-automatizados.md`](contratos-automatizados.md).
- **histórico privado do WhatsApp independente do Mac**: a VPS mantém um cache autenticado do `wacli`. `wey-whatsapp-live-sync.service` captura continuamente as mensagens novas e tem heartbeat com reparo automático a cada cinco minutos. `tools/orquestrar_conciliacao_whatsapp.py` pausa essa captura somente durante a janela diária exclusiva, executa a conciliação por valor, detecta cobertura insuficiente, agenda backfill serial, gera uma pendência com pergunta pronta quando a evidência não fecha e solicita a retomada da captura mesmo em caso de falha. O timer simples legado permanece desabilitado para evitar concorrência. O fluxo não envia mensagens pelo WhatsApp, não altera conversas e não possui caminho para bases operacionais.
- **autorreparo dos agentes e canais**: `tools/verificar_openclaw_canais.py` combina somente sinais leves: estado dos serviços, JSON/arquivos e vínculos dos agentes, endpoint local `/readyz`, último estado observado do provedor WhatsApp, associação dos bots aos grupos Telegram e uma leitura autenticada mínima do Supabase (DNS, TLS e REST). Ele não inicia um segundo runtime OpenClaw. O parser aceita o schema atual `agents.entries` e mantém compatibilidade com o legado `agents.list`. Cada comando roda em um grupo de processos isolado; no sucesso ou timeout, descendentes remanescentes são encerrados, evitando workers órfãos. Os grupos são conferidos sem mensagem pelos métodos `getMe` e `getChatMember` da Bot API; o cache de quatro minutos impede duplicar essas consultas na segunda passagem pós-reparo. `config validate`, limpeza de índices de sessão e canários de modelo permanecem verificações manuais de implantação/manutenção, pois cada CLI offline materializa o runtime e não pode disputar memória com o Gateway dentro do timer. A decisão de restart usa o readiness barato do serviço; CPU momentaneamente alta do event loop não é tratada isoladamente como falha nem provoca reinício. Um XLSX mínimo descartável percorre o `arquivo_grupo_router.py` em `--dry-run`, sem sessão e sem Supabase. Como o sandbox do Juan não dispõe de DNS externo confiável, `ConfinexClient` encaminha consultas e escritas não operacionais de revisão por uma fila privada ao `juan-confinex-db-bridge.service`, supervisionado no host. O adaptador de `ConfinexClient` encaminha escritas somente para tabelas de revisão. A ponte geral mantém também ações legadas mutantes; não há bloqueio global de todas as tabelas operacionais. Ela repete somente leituras, nunca `POST` ou `PATCH`. O leitor de continuidade tem sua própria restrição exclusiva a `get_read`. A cada cinco minutos, falhas recuperáveis reiniciam somente o componente correspondente: Gateway quando o próprio readiness confirma indisponibilidade, trabalhador OCR, ponte Confinex, Chrome ou timer de saúde oficial do Wey; falha isolada de Bot API, diretório ou probe de canal alerta sem reiniciar um Gateway saudável. Uma falha real de resolução no host reinicia `systemd-resolved`, sem acoplar o Gateway a falhas do Confinex. Credenciais inválidas, regressões estruturais e do roteador são detectadas e alertadas, porém não disparam reinícios inúteis nem mutação automática de segredo/código. Depois todos os gates são revalidados. Nenhum teste ou reparo envia mensagem aos grupos. Um bot removido de grupo ou configuração estrutural perdida é detectado e alertado, mas não é recriado automaticamente.
- **resiliência do cliente Supabase**: leituras `GET` repetem somente erros transitórios de transporte, no máximo três vezes e com espera progressiva. Respostas HTTP não são mascaradas. Escritas e RPCs continuam com tentativa única para não duplicar efeitos; compras usam sua chave persistente para reconciliar resultados incertos.
- **conciliação documental somente leitura**: `tools/conciliar_documentos_operacionais.py` cruza uma ou mais exportações fiscais do Agronotas, uma ou mais fichas detalhadas complementares do IMA, um ou mais OFX e planilha de negócios. A combinação preserva históricos, deduplica documentos, lançamentos e períodos IMA sobrepostos, exclui GTAs graficamente riscadas como canceladas, distingue último documento da data final consultada e não trata como pendência documentos fora do período coberto pela ficha IMA. Menção isolada a boi/gado em insumo não caracteriza movimentação animal. Identificadores iguais geram candidatos fortes; valor/data gera apenas candidato provável; duplicidades e ambiguidades permanecem sem vínculo. A ferramenta não possui `--executar`, não chama Supabase e guarda a saída sensível somente em `docs/privado/`. Consulte [`docs/consolidacao-fontes-operacionais.md`](consolidacao-fontes-operacionais.md).
- **monitor fiscal proativo do AgroNota**: o skill da VPS consulta emitidas e recebidas, baixa XMLs idempotentemente e chama `tools/monitorar_agronota.py`. Toda NF de venda emitida entra na indexação, sem significar automaticamente negócio novo. A GTA é lida de `infCpl`, `infAdFisco`, `xPed` ou `infAdProd`; GTA ou referência fiscal com uma única correspondência ligam o documento ao negócio existente, enquanto múltiplas correspondências permanecem ambíguas. A revisão classifica a nota como documento existente, complemento documental ou de animais, possível negócio novo ou relação ainda a conferir. O monitor pode enriquecer uma revisão aberta quando surge evidência, preservando a auditoria anterior. A varredura diária reconcilia a mesma janela de 30 dias usada no download, evitando que documentos anteriores à implantação do monitor fiquem fora da fila; as três execuções incrementais usam três dias. `--numero-nota` permite reprocessamento idempotente e estritamente direcionado de uma nota histórica, sem depender de `criado_em`. O heartbeat não consulta a API a cada cinco minutos: ele prova que os agendamentos, os executores e o log recente estão saudáveis. Seu cliente escreve apenas no staging fiscal, rascunhos, pendências e eventos; compra, venda, abate e pesagem não podem ser endereçados. O extrato bancário nunca é buscado: permanece pendente até ser enviado ao Juan.
- **Sheets formalmente legado**: o inventário privado do Drive confirmou planilhas de confinamento, mas nenhum arquivo foi aberto ou alterado. Sheets/Apps Script permanece como compatibilidade e histórico durante a transição; Supabase é a fonte dos dados operacionais confirmados. O gate de migração e reversão está em [`docs/google-sheets-legado.md`](google-sheets-legado.md).
- **bases do simulador entre aparelhos**: `confinex_bases` mantém somente as premissas reutilizáveis de cada confinamento, separadas de estudos, avaliações e operações. A RLS restringe leitura e escrita ao usuário autenticado; `anon` e `public` não recebem acesso. Ao abrir o Confinex, o catálogo online é mesclado com o cache local sem substituir o estudo corrente; salvar, atualizar ou apagar uma base replica a mesma ação online. Bases antigas ficam locais até a ação explícita **Sincronizar bases**, evitando transmissão silenciosa. A migração aditiva `supabase/migrations/202608120001_confinex_bases_online.sql` foi aplicada e verificada em 12/08/2026 sem criar bases ou alterar tabelas operacionais.
- **contexto por grupo**: `contextos_canais` registra a chave canônica, o nome humano, o canal, o ID técnico e o escopo. `operation_drafts`, `pending_actions`, `eventos` e `memorias_agentes` repetem o vínculo necessário à auditoria. Nas memórias, `escopo` mantém o alcance funcional existente e `contexto_escopo` identifica grupo/conversa direta/sistema. O frontend usa somente `contexto_nome`; `origem_conversa_id` permanece oculto e nunca recebe um nome humano. A migração aditiva e o dry-run protegido estão em [`docs/contextos-por-grupo.md`](contextos-por-grupo.md).
- **abate**: `abates` (cabeçalho), `abate_animais` (romaneio por animal — schema alinhado jul/2026: `seq`, `descricao`, `classificacao`, `meia_esq`/`meia_dir`, `peso_kg` = carcaça, `vlr_kg`/`vlr_arroba`/`vlr_total`, `bonus`, `penalizacao`, `condenacao`; não guarda peso vivo/balança nem hora de passagem).
- **promissórias** (skill): tabela `promissorias` (numero pk `NNN/AAAA`, credor, cpf, valor, vencimento, praça, negocio_id, status aberta/quitada).
- **gestão com escrita estritamente delimitada**: `financeiro.html` lê `fluxo_caixa`, `emprestimos`, `promissorias`, `transacoes_banco` e o staging bancário; sua única escrita preparada é a RPC `decidir_conciliacao_candidata`, que exige motivo e altera apenas a proposta no staging com histórico. `pendencias.html` lê `operation_drafts`, `pending_actions`, `pendencias_documentos`, `operacoes` e `confinex_avaliacoes` com suas estimativas; `eventos.html` lê `eventos`. `js/cfagro-gestao.js` recupera contexto humano também de estruturas legadas e aninhadas, descarta JSON/UUID/ID de grupo, associa cada linha a uma área operacional legível e deriva a ausência de planejamento sem criar registros duplicados. A interface financeira tolera a ausência isolada da conciliação bancária; Pendências mantém as fontes independentes disponíveis e só deriva o planejamento quando as duas fontes necessárias foram carregadas.
- **modelo financeiro preparado, não aplicado**: `supabase/migrations/202607240001_financeiro_compromissos.sql` propõe, de forma aditiva, `financeiro_compromissos`, `financeiro_parcelas`, `financeiro_pagamentos`, `financeiro_renegociacoes`, `financeiro_lembretes` e a view `v_financeiro_compromissos`. O arquivo não migra dados operacionais, habilita RLS e concede somente `select` a `authenticated`. Ele exige homologação e autorização explícita antes de qualquer aplicação.
- **staging da consolidação privada**: `supabase/migrations/202608130001_staging_consolidacao_privada.sql` separa importação, revisão e promoção. `fontes_importacao` identifica cada fonte por hash; `negocios_candidatos`, `negocio_versoes` e `evidencias_negocio` preservam consolidação e histórico; `transacoes_banco_staging` deduplica OFX por conta + FITID; `conciliacoes_candidatas` admite rateio muitos-para-muitos; `vinculos_documentais_candidatos` preserva GTA/NF sem associação automática; `decisoes_consolidacao` mantém o antes/depois imutável das revisões. `exportar_snapshot_consolidacao.py` e `auditar_staging_consolidacao.py` fornecem prova somente leitura por contagem e assinatura; `importar_ofx_staging.py` limita a entrada bancária às duas tabelas de staging; `materializar_revisoes_staging.py` cria uma única tripla determinística por candidato/grupo de duplicidade de alta prioridade, mantendo campos faltantes e versões distintas para decisão; `propor_conciliacoes_staging.py` cria apenas alocações pendentes em alvo único, sem atualizar a transação ou o alvo. Todas as tabelas têm RLS, leitura autenticada e escrita apenas pelo executor. Nenhuma confirmação nessa camada altera tabelas operacionais.
- **investigações proativas preparadas, não aplicadas**: a proposta `202608290001_investigacoes_revisao.sql` acrescenta um plano de controle sem substituir o staging. Adaptadores somente leitura produzem tarefas e referências a evidências; alternativas e pendências permanecem explicáveis. `tools/materializar_revisoes_staging.py` segue como única definição da tripla de revisão. No modo protegido, `materializar_revisao_investigada` cria a tripla, valida todos os membros/timestamps do grupo, vincula e anexa em uma transação; falha não deixa revisão parcial. O banco usa lease/fencing para resultados e travas compartilhadas para impedir promoção com investigação ativa. A preparação protegida é outra RPC atômica, `SECURITY DEFINER` exclusiva de `service_role`, com owner, `search_path` e ACL atestados; o navegador dependerá de um mediador autenticado no servidor e nunca poderá receber a credencial privilegiada. Sem o mediador, flag ativa falha antes de qualquer escrita e sem fallback legado. Evidência que chega depois de uma promoção terminal entra na outbox ativada por `202608290002`: `sem_gravacao` pode gerar sucessora do retrato selado, enquanto `com_gravacao` e corretiva stale exigem getter sanitizado, replanejamento explícito, plano novo e CAS. Revisão corretiva antiga é preservada, cancelada e auditada; nenhuma tabela operacional é reescrita. Nenhum planejador, consumidor, worker, timer, trigger de origem ou adaptador está ativo nesta fase. As migrações não foram aplicadas, a flag está desligada e nenhum dado foi escrito. Consulte [`docs/investigacoes-proativas.md`](investigacoes-proativas.md).
- **decisão bancária aplicada em 22/08/2026**: `supabase/migrations/202608220001_decisoes_conciliacao_financeira.sql` adicionou uma RPC `SECURITY DEFINER` executável somente por usuário autenticado. A função bloqueia usuário anônimo, decisão inválida, motivo vazio e conflito com decisão anterior; usa bloqueio de linha para concorrência e não duplica histórico quando a mesma decisão é repetida. A transação atualiza somente `conciliacoes_candidatas` e insere em `decisoes_consolidacao` e `eventos`. A verificação confirmou função ativa, `search_path=public`, acesso de `authenticated`, bloqueio de `anon` e assinaturas idênticas nas 20 tabelas auditadas.

- **sessão do WhatsApp**: antes de reparar, o heartbeat consulta `wacli doctor` em modo somente leitura. Falha transitória com sessão válida permite reinício; sessão ausente ou revogada bloqueia o reinício, gera `wacli_reautenticacao_necessaria` e aguarda novo pareamento legítimo. `wey-whatsapp-live-sync.service` não reinicia sozinho, evitando ciclo após resposta 401. O canal WhatsApp nativo do OpenClaw recebe proteção equivalente: quando o probe está indisponível e o gateway registra logout, `whatsapp_openclaw_reautenticacao_necessaria` evita reiniciar o gateway em ciclo. Uma falha independente do Telegram ainda pode reiniciá-lo.
- **ambiente do heartbeat**: a unidade replica `HOME`, `TMPDIR` e o `PATH` do Gateway. Esse contrato inclui o executável `op`, necessário para resolver as referências protegidas de token também no contexto isolado do systemd. Sem ele, o probe pode declarar Telegram e WhatsApp indisponíveis mesmo quando os canais continuam conectados.

## Fila de revisões e promoção operacional

O fluxo seguro é: Telegram/Juan → rascunho separado pelo nome do contexto → revisão visual → correção guiada → aprovação → preparação de uma pendência → confirmação em nova mensagem no mesmo contexto → promoção controlada → dado operacional → evento de auditoria → histórico consultável. Preparar ou aprovar não grava dado operacional.

Para foto ou PDF, a presença de `MediaPath` ou `MediaPaths` obriga Juan a chamar primeiro `arquivo_grupo_router.py`; as ferramentas internas de PDF, imagem e OCR de pesagem não podem anteceder o roteador. O roteador classifica a compra antes de aplicar o fluxo de pesagem, combina o texto da mensagem com os campos visuais e tenta montar o extrato completo. Ele apresenta o que leu, calcula apenas quando houver base suficiente e lista objetivamente os dados ausentes.

O processo do agente permanece em sandbox com escrita limitada à pasta de trabalho. Como esse ambiente não acessa o OCR externo, `compra_documento_ocr.py` entrega a leitura a um trabalhador local supervisionado, que usa OpenClaw/OpenAI fora do sandbox, processa páginas de PDF em paralelo e mantém cache identificado pelo conteúdo do arquivo. O retorno volta ao mesmo roteador; uma indisponibilidade ainda permite tentativa local com Tesseract. O runtime não pede autorização preliminar para esse comando local já confinado. Nenhuma leitura gera escrita automática; a criação de rascunho em `operation_drafts` é apenas uma opção oferecida ao final da conversa.

O handler de pesagem também aceita foto e PDF, usa OpenClaw/OpenAI primeiro e
Anthropic como fallback. Para impedir rejeição de anexos grandes, toda imagem
destinada ao fallback é normalizada para JPEG e reduzida antes do envio; a
bateria da VPS testa esse limite com arquivo sintético e remove o temporário.

`operation_drafts` contém o material revisável; `pending_actions` contém a ordem de promoção e seu estado; `eventos` preserva decisões e resultados legíveis. A promoção admite somente `compras`, `vendas`, `pesagens_caderno` e `abates`. O executor assume a pendência por comparação de estado antes da inserção. Uma falha antes da inserção termina em `erro`; uma falha depois dela termina em `erro_pos_gravacao`, conserva o ID operacional e nunca deve ser executada novamente sem reconciliação.

Para compras, a proteção persistente no banco já está ativa. A chave vem da
pendência confirmada, e timeout sem registro reconciliado nunca provoca novo
`POST` automático. O cliente e o executor já foram implantados na VPS após
backup, testes simulados e prévia real somente leitura, sem promoção nem
persistência da chave.

`memorias_agentes` e `contexto_handoff` dão continuidade ao contexto de Juan e à passagem entre agentes, mas não aprovam promoções nem substituem os registros de auditoria. O vínculo operacional é feito pelos IDs do rascunho, da pendência, do evento e do registro de destino; na interface, a referência humana é sempre o nome do grupo.

Memória permanente aceita somente decisão, preferência, regra, exceção ou
aprendizado reutilizável. Fatos numerados de compra, venda, pesagem e abate
ficam em rascunhos, eventos ou tabelas operacionais. O contrato Juan/Ceci e a
auditoria somente leitura estão em
[`docs/memoria-agentes.md`](memoria-agentes.md).

O contrato das tabelas, o significado dos estados, as ferramentas, os testes e o procedimento de reversão estão em [`docs/fila-revisoes.md`](fila-revisoes.md).

## Validação contínua

### Recuperação de contexto antes do modelo

A camada ativada em 05/09/2026, `recuperar_contexto_juan.py`, lê sessões locais do Juan
com identidade exata de grupo/tópico. O adaptador `continuidade_juan.mjs`
acrescenta evidências limitadas em `untrustedContext` antes da resposta,
preservando a mensagem atual e os gates de escrita existentes. Histórico não
é banco: persistência permanece não verificada até consulta do registro atual.
Pedidos genéricos recebem candidatos recentes, não vínculo automático.
Extratos detalhados são priorizados para que respostas repetidas sobre a
ausência de registro não escondam os dados recebidos. A validação após backup
e reinício usou o ponto de entrada instalado e histórico privado, sem chamada
ao modelo ou envio ao grupo; confirmou também consultas GET pela ponte e
assinaturas das tabelas inalteradas. O contrato, fluxograma, limites dessa
prova e reversão estão em [`continuidade-juan.md`](continuidade-juan.md).

A consulta complementar `consultar_continuidade_juan.py` tem uma capacidade
restrita: somente `get_read` com rotas construídas para rascunhos e pendências
do grupo autenticado, seguidas de compras com alvo explícito. Compara os
vínculos de ida e volta; contexto contraditório ou dois alvos não são resolvidos
automaticamente. Não carrega credenciais, não usa HTTP direto, não altera a
ponte e não adiciona um executor de correções. A consulta é disponibilizada ao
agente separadamente da recuperação local, com limite de tempo e linhas. Sua
prova por execução direta não equivale a provar uma nova resposta no Telegram.

O ensaio `prova_modelo_continuidade.mjs` separa completion e ferramentas, com
uma consulta fixada por identidade e hashes; ferramentas mutantes não chegam
ao executor. A bateria cobre as recusas com fixtures fictícias. O replay legado
de mídia do agente fica bloqueado antes de acesso externo até receber isolamento
equivalente: uma instrução de dry-run não protege capacidades de produção.

O próximo contrato de comissão (`complemento_comissao_juan.py`) permanece puro
e inativo. Sua migração foi aplicada com autorização específica em 06/09/2026:
acrescenta três funções, três triggers e um
schema privado com uma tabela de capacidades transitórias, sem backfill nem
mudança de RLS existente. A RPC exige retratos completos vigentes, atualiza
rascunho/pendência e registra evento na mesma transação; a capacidade privada
é consumida pelos triggers, não pelo cliente. Recibo de replay exige origem,
autoria, contexto e resultado exatos. A comissão é um valor final separado da
base do vendedor, nunca um incremento acumulativo. Somente o novo contrato
`comissao-juan-v1` congela o par contra escritores antigos; dados legados não
são reescritos. Nenhuma comissão é transportada para compra automaticamente.
As assinaturas das dez tabelas auditadas e do catálogo anterior permaneceram
idênticas após a instalação. Os papéis clientes não têm acesso ao esquema ou
à tabela privada; nenhuma capacidade transitória ficou armazenada. A instalação
não conectou a RPC ao Juan nem habilitou edição de comissões reais.
Estado, testes e gates de ativação em [`complemento-comissao-juan.md`](complemento-comissao-juan.md).

`tools/test_ecossistema.py` é a entrada única da bateria permanente. No modo
padrão, reúne testes Python, contratos de segurança, simulações da fila,
verificação sintática do JavaScript de `revisoes.html` e `git diff --check`.
Opcionalmente, compara contagem e assinatura dos IDs das tabelas auditadas no
Supabase antes e depois de uma leitura e executa na VPS o verificador efêmero
`tools/test_juan_vps.py`.

O GitHub Actions roda a parte local em push, pull request e semanalmente, sem
segredos. `python3 tools/test_ecossistema.py --completa` é o caminho único para
a prova local + VPS; ele exige o contexto privado por variáveis de ambiente e
ativa os arquivos reais e a trajetória do Juan. A prova completa não é
agendada no GitHub nem copiada para cron da VPS, pois o servidor não possui
clone canônico deste repositório.

A auditoria de navegação usa `tools/auditar_ecossistema.py` como orquestrador,
`tools/auditar_ecossistema_browser.js` para abrir todas as páginas em Chromium e
`tools/auditar_ecossistema_webkit.js` para provar a abertura do Confinex no motor
do Safari/iPhone. Ela testa acesso direto, recarga, clique,
voltar, item ativo, shell, estouro horizontal, console, HTTP e falhas de
requisição. No WebKit, uma segunda prova atrasa e interrompe o primeiro pacote;
a página precisa buscar uma nova cópia automaticamente e montar uma única interface.
Financeiro, Pendências e Eventos também recebem cenários isolados
com cliente Supabase simulado. Eles cobrem positivo, vazio e falha; Financeiro
e Pendências incluem ainda falha parcial de uma fonte. Um contador reprova
qualquer tentativa de mutação, e a prova confere filtros, linguagem humana,
vínculos de origem e ausência de identificadores técnicos. As capturas e os
relatórios JSON/Markdown são publicados como artefato do workflow.

O verificador da VPS não é instalado no servidor e não cria rascunho nem
lançamento. Ele compila os handlers, roda seus testes, valida a configuração
OpenClaw e os serviços, processa foto e PDF reais em `--dry-run` e, quando
solicitado, inspeciona a trajetória do agente para provar que o primeiro acesso
ao anexo foi pelo roteador. A assinatura de nove tabelas — inclusive memória e
continuidade — deve permanecer idêntica. Comandos e cobertura detalhada estão
em [`docs/testes-ecossistema.md`](testes-ecossistema.md).

## Confinex (confinex-app.latest.js, ~110 KB / 2.120 linhas)

Bundle esbuild legível de `src/confinex-entry.jsx` + `confinex_work.jsx` (fonte NÃO está no repo). React com hooks, JSX pré-compilado, CSS injetado via template string (tema em `var T`). Raiz: componente `Confinex()`.

### Persistência
- localStorage: `confinex:last-state:v3` (auto-save e contingência das bases), `confinex:restore-before-reset:v1` (snapshot antes de reset), `confinex:named-versions:v1` (até 80 versões), `confinex:sheets-backend-url`, `confinex:device-id:v1`; legado migrado: `confinex:last-state:v2`.
- Google Sheets via Apps Script: compatibilidade legada acionada somente por escolha explícita na seção **Cópia online e segurança**. A abertura do Confinex não faz consulta nem gravação automática. Depois de **Carregar cópia** ou **Salvar cópia**, `cloudReadyRef` habilita a sincronização daquela sessão; leitura JSONP (`sheetsJsonp`, timeout 12s), escrita `sheetsPost` (ações `getState/saveState/getVersions/saveVersion/deleteVersion`) e `sheetsBeacon` no `pagehide` mantêm debounce de 10s e o carimbo `clientUpdatedAt` para detectar conflito entre aparelhos.
- Supabase: `confinex_testes` recebe versões nomeadas quando há sessão autenticada. Integrações externas e agentes usam `submeter_negocio_confinex`, que cria uma avaliação `rascunho` e congela a estimativa original. O nome do grupo Telegram é a referência operacional exibida e informada pelo usuário; o ID é um vínculo técnico opcional, capturado pela integração a partir do contexto do chat e oculto nas telas. A fila em **Operações → Confinamento** (`confinamento.html`) mostra os indicadores e permite aprovar pela RPC `aprovar_negocio_confinex` (`iniciado`) ou recusar pela RPC `recusar_negocio_confinex` (`cancelado`, preservado para auditoria); o simulador não decide submissões externas. Negócios iniciados permitem ajustar o prazo operacional pela RPC `ajustar_prazo_confinex`; `confinex_ajustes_prazo` preserva cada prazo anterior, novo prazo, saídas previstas, motivo, autor e horário, sem alterar a estimativa congelada. A ação direta **Iniciar negócio** continua disponível no simulador para uma decisão já confirmada. `confinex_consolidacoes` e `confinex_desvios` guardam realizado, desvios e comentários. Sheets permanece somente durante a transição.

### Comparação de rentabilidade
- Cenários são classificados pela rentabilidade mensal bruta (`rentMensal`), com lucro bruto e rentabilidade total bruta como desempates.
- A rentabilidade mensal bruta é o número de maior destaque nos cartões. Lucro e rentabilidade líquidos permanecem complementares e explicitamente nomeados.
- Quando há operação financeira, a tela mostra o tipo, o período em dias, o custo e a mudança líquida de `rMliqSemAdiantamento` para `rMliq`, sem alterar a métrica bruta principal.
- `calcImpactoOperacaoFinanceira` separa adiantamento de capital de antecipação do recebimento. No segundo caso, `taxaMensalFluxos` calcula a rentabilidade mensal pelos fluxos datados do capital, do recebimento antecipado e do saldo final.
- `js/confinex-resultado-financeiro.mjs` define o contrato comum de receita, custos operacionais, lucro bruto, componentes financeiros e lucro líquido. `custoDinheiroOperacao` reúne compra, frete e parcelas do confinamento; todos reduzem o líquido uma vez. Adiantamento ou antecipação são componentes adicionais. A função separada de VP traz receita e desembolsos ao dia zero sem contaminar o lucro nominal.
- `js/confinex-revenda-equivalente.mjs` mantém isolada a referência de preço de revenda que iguala o lucro líquido total do confinamento. Ela compara lucro, preço disponível, desconto comercial, tributos, custos e custo do dinheiro da revenda sem alterar resultado, VP ou ranking dos cenários.
- A comparação inclui custo da arroba posta, custo da arroba líquida produzida, custo marginal, frete diluído e produção + frete por arroba produzida.
- `calcEvolucaoTempo` avalia a evolução de cada cenário entre 60 e 150 dias com a curva BGI correspondente ao mês de cada saída; a mesma série alimenta a tela e o PDF e substitui a antiga indicação de ponto ótimo.
- `RelatorioComparativo` mantém no DOM uma versão exclusiva para impressão/PDF com resumo ordenado, ficha de todos os cenários e respectivas evoluções, independentemente da aba ativa.

### Estado
`estadoAtual()` = `{lote, cenarios (até 5, o 5º nasce "Revenda"), confinamentos (modelos salvos), historico (testes de sensibilidade), scAtivo, resultados, data, versao:"1.3-supabase"}`. Defaults em `defaultLote` e `defaultSc(i)`. Cada cenário/base salva persiste `pagamentoConfinamento` (`adiantado`, `mensal` ou `final`), `referenciaTransporte` (`transporte_na_entrada`, `transporte_na_producao` ou `comparar`) e, quando rota automática foi calculada, `distanciaFonte`, `distanciaCalculadaEm`, `distanciaEstudoId` e `distanciaCongeladaEm`; snapshots antigos assumem a referência legada de transporte na entrada e ausência de distância congelada. `lote.cotacoesB3` guarda a curva compartilhada do estudo, indexada por código de contrato; os cenários preservam uma cópia sincronizada do preço para compatibilidade com cálculos e snapshots antigos.

### Integrações

Desde 01/08/2026, a busca automática de contratos BGI usa o scanner público de
futuros do TradingView (cotação B3 com 15 minutos de atraso) entre os endpoints
oficiais da B3 e o fallback do Yahoo. Isso mantém a curva atualizável quando o
endpoint `DailyFluctuationHistory` responde com erro transitório.

- **Cotação B3**: `buscarPrecoB3PorContrato` — cascata API B3 (`InstrumentPriceFluctuation`) → `DailyFluctuationHistory` → Yahoo (`{contrato}.SA`) → CEPEA (scrape via proxy allorigins.win). A seção geral Mercado BGI consulta simultaneamente todos os vencimentos usados no estudo e sincroniza cenários do mesmo contrato. `js/confinex-bgi.mjs` mantém a origem automática/manual, preserva valores manuais durante atualizações em lote e recusa ausência como zero. Alterar `dataEntrada` ou `diasCiclo` atualiza o vencimento sugerido e carrega somente a cotação daquele contrato; sem cotação, o preço é limpo para impedir reaproveitamento silencioso do vencimento anterior. Em parceria, o contrato vem automaticamente da **data de saída** (`dataEntrada + diasCiclo`); em matéria seca e outras modalidades não-parceria, o vencimento pode ser escolhido. Códigos de mês F,G,H,J,K,M,N,Q,U,V,X,Z.
- **Distância de frete**: `calcularDistancia` usa `window.CONFINEX_GOOGLE_MAPS_KEY` ou `CONFINEX_DISTANCE_PROXY`; sem chave, abre Google Maps para copiar km manualmente.
- **Referências de transporte**: `js/confinex-referencias-transporte.mjs` calcula as leituras “transporte na @ de chegada” e “transporte na @ produzida”, além de perda bruta, recuperação e perda líquida. São métricas auxiliares; o motor financeiro e o ranking não são alterados.

## Deploy

`.github/workflows/deploy.yml`: push na `main` → checkout → configure-pages → upload-pages-artifact (`path: '.'`, repo inteiro, sem build) → deploy-pages. Publica em `https://pablofaraujo.github.io/Confinex/`.

## Dívidas técnicas

1. `central.html` legada coexiste com `index.html`; `bgi.html` linka para a legada.
2. Fonte JSX do bundle React fora do repo; o bundle legível e o pacote móvel gerado ficam versionados.
3. O shell e os componentes principais são compartilhados; o Confinex ainda injeta CSS próprio dentro do bundle React, embora seus tokens visuais estejam alinhados ao DS.
4. Credenciais Supabase e URL do Apps Script hardcoded em todas as páginas.
5. Confinex ainda mantém Sheets/localStorage como compatibilidade temporária; negócios iniciados e testes autenticados já possuem modelo Supabase, mas a migração operacional precisa ser homologada antes de remover o Apps Script.
6. JSONP + scrape CEPEA + heurística `extrairNumeroB3` (aceita 100–800) são frágeis.
7. `rolar()`/`encerrar()`/`encerrarParcial()` sem transação (o parcial faz 3+ escritas sequenciais: update da posição, insert da parte fechada, rateio das alocações).
8. Deploy publica tudo, inclusive `promissoria-skill.zip`.
9. Sem lint ou package.json; a bateria Python/Node cobre o fluxo crítico e
   roda pelo GitHub Actions, mas ainda não há análise estática geral dos apps.
10. `.github/workflows/atualizar-painel-boi-gordo.yml` roda em dias úteis e consulta diretamente `DailyFluctuationHistory` da B3 para os doze vencimentos a partir do mês corrente. Somente respostas `OK`, com negócio positivo e pregão de até sete dias, podem atualizar `dados/painel-boi-gordo.json`; qualquer falha preserva o último arquivo válido e reprova o workflow. `atualizadoEmB3`, `referenciasAtualizadasEm` e `dataFonte` impedem que indicadores, físico, manchetes ou contexto antigos pareçam renovados junto com a curva. O ágio contra o físico permanece vazio até existir referência física contemporânea. CEPEA oferece API formal sob contratação; ela não foi contornada por raspagem frágil nem substituída por dado inventado.
