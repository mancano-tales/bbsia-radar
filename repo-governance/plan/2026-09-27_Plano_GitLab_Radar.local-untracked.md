---
tipo: Plano
titulo: "Adicionar descoberta de projetos públicos do GitLab ao bbsia-radar"
issue: null
status: PROPOSTO
criado: "2026-09-27 15:24"
concluido: null
autor_humano: "Tales Mançano"
aprovacao_autor: "No chat em 2026-09-27, o autor determinou que o GitLab seja incluído no radar. Este plano propõe o recorte técnico; não registra aprovação para coletar dados nem para alterar a primeira amostra antes da aprovação dos detalhes no chat."
agentes:
  orquestrador: "Codex / GPT-6 / desktop"
  executor: null
  auditor: "GPT-6-Sol (rascunho revisado em 2026-09-27)"
tarefas:
  - { desc: "WP1 — aprovar o recorte do GitLab e revisar contrato, consulta e orçamento", status: pendente }
  - { desc: "WP2 — implementar coleta pública pela API oficial do GitLab com cache e limites", status: pendente }
  - { desc: "WP3 — integrar GitLab à normalização, sementes, corpus e documentação", status: pendente }
  - { desc: "WP4 — atualizar a issue #14 e executar uma amostra somente após nova aprovação explícita", status: pendente }
relacionados: ["repo-governance/plan/2026-09-27_Plano_Coleta_Exploratoria.md", "repo-governance/plan/2026-09-27_Plano_Website_Quarto.md"]
news: []
---

# Plano: incluir GitLab nas fontes do radar

> **Issue relacionada:** #14 (o escopo GitLab ainda precisa ser registrado após aprovação).

## Objetivo

Adicionar o GitLab como terceira fonte de descoberta do `bbsia-radar`, ao lado do GitHub e do
Hugging Face. A proposta é identificar projetos relevantes publicados no GitLab.com, normalizá-los
no corpus atual e permitir que sejam avaliados pelo Decifra e pela revisão humana. A inclusão no
relatório público só ocorre depois das mesmas revisões e controles de proveniência usados para as
outras fontes.

O pedido do autor para incluir GitLab está registrado no chat em 2026-09-27. Este plano está
`PROPOSTO`: ainda precisa da aprovação do recorte técnico e não autoriza chamadas à API, alteração da
primeira coleta nem publicação de resultados.

## Estado atual e dependências

- Os coletores disponíveis neste repositório consultam o GitHub REST e a API do Hugging Face. Não há
  coletor GitLab, mapeamento de plataforma GitLab no corpus, nem referência ao GitLab na descrição
  atual do projeto.
- A coleta exploratória está na issue #14 e no
  [`2026-09-27_Plano_Coleta_Exploratoria.md`](2026-09-27_Plano_Coleta_Exploratoria.md). O escopo
  aprovado anteriormente cobre GitHub e Hugging Face; a execução ainda aguarda autorização para os
  termos `Transcritório` e `BERTimbau` e a conta Hugging Face `neuralmind`.
- O autor também solicitou um site Quarto. A estrutura HTML/PDF está na PR #18, que continua
  aguardando revisão do autor; a integração da tabela depende da primeira amostra real.
- Recomenda-se implementar e documentar o GitLab antes da primeira coleta real, para que a amostra
  inicial possa cobrir as três fontes. Isso exige atualizar o escopo e o orçamento da issue #14 após
  a aprovação deste plano; nenhuma consulta acontece automaticamente.

## Recorte técnico proposto

1. **Instância inicial:** GitLab.com somente. Instâncias self-managed ficam fora da primeira versão, pois cada uma pode ter configurações e limites próprios.
2. **Descoberta:** usar a API REST oficial v4, `GET /projects`, sem token, com `search=<termo>`, `visibility=public`, `simple=true`, `page=1`, `per_page=100`, `order_by=created_at` e `sort=desc`. `search` faz correspondência parcial, sem distinção entre maiúsculas e minúsculas, em nome, caminho ou descrição; não busca o conteúdo integral do repositório. Termos múltiplos são combinados com AND. Não presumir equivalência entre grafias com e sem acento. Registrar consulta, parâmetros, `Link`/página seguinte e truncamento; não seguir a segunda página nem inferir que resultado vazio significa inexistência.
3. **Acesso público e contrato de campos:** chamadas anônimas retornam somente projetos públicos e campos limitados. Exigir `visibility == "public"` antes de persistir no cache; ausência do campo ou valor diferente rejeita o registro. Confirmar em fixtures offline quais campos `simple=true` fornece; campos ausentes ficam explicitamente como NA e não podem ser completados por consultas extras fora do orçamento.
4. **Enriquecimento:** para os candidatos selecionados pelo limite global, tentar somente o arquivo `README.md` na raiz. Chamar `HEAD /projects/:id/repository/files/README.md?ref=HEAD` para ler `X-Gitlab-Size`; a proposta de teto é 256 KiB. Se o arquivo não existir ou exceder o teto, não fazer GET. Para arquivo elegível, buscar pelo endpoint de arquivo com `ref=HEAD`, caminho codificado e redirecionamentos automáticos desabilitados. Reservar duas tentativas por documento (HEAD + GET), validar o tamanho antes de decodificar e cachear o conteúdo. Não procurar nomes/caminhos alternativos, nem baixar/clonar o repositório inteiro. Registrar `3xx`, `403`, `404` e `429` sem repetir automaticamente.
5. **Orçamento:** manter no máximo dez documentos enriquecidos no total entre GitHub, HF e GitLab. Reservar até 25 tentativas HTTP na rodada: duas buscas GitHub + uma listagem HF + duas buscas GitLab + dez documentos com no máximo duas tentativas cada. O teto atual do código é 23; após aprovação, atualizar `radar_novo_orcamento()` e todos os validadores para 25 antes da coleta. O teto reserva máximo; registrar tentativas efetivas, respostas e redirecionamentos. Respeitar `Retry-After`, interromper em `429` e nunca ampliar o orçamento local usando o limite amplo do serviço.
6. **Normalização e deduplicação:** mapear a origem GitLab no contrato comum (plataforma, ID, nome, descrição, URL canônica, proprietário/grupo, tópicos e atividade quando presentes). Manter `last_activity_at` com sua origem e semântica; não tratá-lo como data de commit/atualização de código nem como evidência de TRL. Não fundir registros entre plataformas por semelhança de nome: até existir associação explícita e revisada de URLs em `config/seeds.yml`, cada projeto GitLab fica como candidato provisório, com proveniência preservada.
7. **Cache e privacidade:** guardar respostas aprovadas e documentos somente na raiz externa já configurada, com chave de cache por endpoint, parâmetros, projeto, caminho e revisão. Não enviar tokens, não coletar e-mails ou dados privados e não publicar texto integral de README. A tabela pública continua condicionada a revisão de direitos, atribuição, Decifra e validação humana.

## Etapas

### WP1 — decisões e contrato

- Aprovar no chat se a primeira versão cobre somente GitLab.com e entra antes da primeira amostra; recomenda-se sim.
- Aprovar no chat os termos exatos por fonte. `Transcritorio` e `BERTimbau` são consultas propostas, não aprovadas; não presumir equivalência com grafia acentuada ou que produzam resultados no GitLab. A proposta atual da issue #14 para GitHub/HF continua aguardando confirmação.
- Confirmar o teto de README de 256 KiB, a busca somente por `README.md` na raiz, a ordenação `created_at desc`, os campos anônimos realmente presentes e o orçamento de 25 tentativas. Registrar as aprovações neste plano; a issue #14 organiza conversa e progresso, mas não substitui aprovação no chat.

### WP2 — coletor e controle

- Criar funções pequenas em `R/` para busca, validação fail-closed de visibilidade, cache externo, paginação limitada, HEAD/GET com teto e normalização.
- Integrar cada tentativa ao orçamento compartilhado e aos registros de cobertura/erro das fontes atuais.
- Criar fixtures offline para visibilidade ou campos ausentes, resposta vazia, termos com grafias distintas, truncamento, `HEAD`/`GET`, arquivo no limite/acima do limite, `3xx`, `404`, `403`, `429` e limites exatos do orçamento.

### WP3 — corpus e documentação

- Integrar `gitlab` ao vocabulário de plataformas e ao fluxo do corpus; só associar URLs multiplataforma depois de vínculo explícito revisado em sementes.
- Conferir `coletar → enriquecer → documento citável → Decifra`, preservando candidatos provisórios e suas origens.
- Atualizar README, About, método Quarto e NEWS para enumerar GitLab e explicar limites de cobertura sem afirmar abrangência de toda a plataforma.

### WP4 — primeira amostra

- Somente após merge do coletor, registrar consultas e orçamento na issue #14 para coordenação, atualizar o plano de coleta e obter aprovação explícita do autor no chat antes de qualquer chamada.
- Executar apenas a amostra aprovada, com cache externo validado. Não publicar candidatos nem ativar GitHub Pages como efeito da coleta.

## Critérios de aceite

- O coletor usa somente a API oficial do GitLab.com, sem token, e falha fechado se não confirmar `visibility=public`.
- Cada consulta usa termos, ordenação e página aprovados; o método explica a busca parcial por nome/caminho/descrição, o truncamento e o que não pode ser inferido.
- O README passa por HEAD e pelo teto em bytes antes do GET; cada documento reserva no máximo duas tentativas. O orçamento e os estados de erro são registrados sem retentativa ou sondagens alternativas.
- Metadados mantêm URL e semântica da fonte. Só há fusão multiplataforma com vínculo revisado explícito; sem isso, os candidatos ficam provisórios.
- README, About e método listam GitLab sem afirmar cobertura completa.
- Nenhuma coleta real ocorre sem aprovação do autor no chat registrada no plano de coleta.

## Referências oficiais consultadas em 2026-09-27

- [GitLab Projects API](https://docs.gitlab.com/api/projects/): campos de busca, visibilidade, ordenação, termos múltiplos e resultado anônimo limitado.
- [GitLab Repository Files API](https://docs.gitlab.com/api/repository_files/): acesso anônimo a arquivos públicos, HEAD com `X-Gitlab-Size`, conteúdo Base64 e `ref=HEAD`.
- [GitLab REST API — paginação](https://docs.gitlab.com/api/rest/): `per_page` máximo 100 e cabeçalhos/páginas.
- [Visibilidade pública no GitLab](https://docs.gitlab.com/user/public_access/): projetos públicos acessíveis sem autenticação.

A revisão GPT-6-Sol do rascunho foi incorporada. O Antigravity CLI está instalado, mas nesta sessão reportou que não há login; não foi possível obter revisão Gemini do novo plano.

## Aprovação pendente do autor

- Aprovar este plano para implementar GitLab.com antes da primeira amostra, ou ajustar o momento da
  inclusão.
- Confirmar os limites e as consultas exatas antes de qualquer chamada de coleta. O escopo GitHub/HF
  da issue #14 não se estende automaticamente ao GitLab.
- Este pedido de inclusão não aprova coleta real, ampliação de orçamento em produção, publicação de
  registros nem ativação do GitHub Pages.
