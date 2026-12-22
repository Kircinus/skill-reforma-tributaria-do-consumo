<p align="center">
  <img src="assets/banner.svg" alt="Skill Reforma Tributária do Consumo — Kircinus" width="100%">
</p>

<h1 align="center">Skill — Reforma Tributária do Consumo</h1>

<p align="center">
  <strong>Legislação oficial em Markdown para agentes de IA, com cálculo pela Calculadora de Tributos da RFB.</strong><br>
  Respostas citando norma, artigo e data da versão — nunca de memória.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licen%C3%A7a-MIT-green.svg" alt="Licença MIT"></a>
  <img src="https://img.shields.io/badge/Agent%20Skills-padr%C3%A3o%20aberto-blue.svg" alt="Agent Skills — padrão aberto">
  <img src="https://img.shields.io/github/last-commit/Kircinus/skill-reforma-tributaria-do-consumo?label=%C3%BAltima%20atualiza%C3%A7%C3%A3o" alt="Última atualização">
  <img src="https://img.shields.io/github/stars/Kircinus/skill-reforma-tributaria-do-consumo?style=social" alt="Stars no GitHub">
  <img src="https://img.shields.io/badge/IBS%20%C2%B7%20CBS%20%C2%B7%20IS-Reforma%20Tribut%C3%A1ria-127A5B.svg" alt="IBS, CBS e Imposto Seletivo">
</p>

---

## O que é

Uma **skill em padrão aberto (Agent Skills)** sobre a Reforma Tributária do consumo brasileira, com duas frentes complementares:

1. 📚 **Legislação em Markdown** — os textos oficiais das normas (EC 132/2023, LC 214/2025, LC 227/2026, regulamentos e portarias) convertidos para Markdown na pasta [`legislacao/`](legislacao/), para o agente responder **a partir do texto da norma**, citando artigo e data da versão registrada no manifesto de procedência. Norma que não está na coleção é declarada ausente — nunca respondida de memória.
2. 🧮 **Calculadora oficial da RFB** — para cálculo de operação concreta (CBS, IBS e Imposto Seletivo), a skill orienta o uso da **Calculadora de Tributos da Receita Federal**, em vez de montar a conta de memória: a legislação explica a regra, a calculadora executa o cálculo e devolve memória de cálculo e fundamentação legal.

Também orienta a **conversão em massa** de PDF, DOCX e HTML jurídicos para Markdown, com manifesto de procedência (origem, conversor, data e hash).

## Instalação

Copie a pasta inteira do repositório (incluindo `legislacao/`) para o diretório de skills da sua ferramenta de agentes:

```bash
git clone https://github.com/Kircinus/skill-reforma-tributaria-do-consumo.git
cp -r skill-reforma-tributaria-do-consumo <diretorio-de-skills>/legislacao-reforma-tributaria
```

> O nome da skill, declarado no frontmatter do `SKILL.md`, é `legislacao-reforma-tributaria`. Mantenha o `SKILL.md` e a pasta `legislacao/` **juntos**, no mesmo diretório — a skill lê os textos ao lado dela.

Depois de instalada, basta perguntar em linguagem natural (veja os [exemplos](#exemplos-de-perguntas)); o agente carrega a skill quando o assunto é a legislação da Reforma Tributária.

## Como instalar e usar nas principais IAs

Você **não precisa saber programar** para usar esta skill. Ela foi feita também para pequenos empresários, advogados, contadores e consultores que só querem perguntar — em linguagem comum — e receber a resposta com o artigo da lei citado.

Pense na skill como uma **pasta com a legislação organizada e as instruções de como a IA deve responder**. Você entrega essa pasta para a sua IA uma única vez; depois, é só fazer perguntas.

> 💡 Dois termos que aparecem abaixo, sem mistério:
> - **GitHub** é o site onde os arquivos ficam guardados, como uma pasta pública na internet.
> - **ZIP** é um arquivo compactado: vários arquivos “embrulhados” em um só, para baixar e enviar de uma vez.

### Antes de começar: baixe os arquivos (2 minutos)

1. Abra a página da skill no GitHub: https://github.com/Kircinus/skill-reforma-tributaria-do-consumo
2. Clique no botão verde **Code** e depois em **Download ZIP**. O arquivo será baixado para o seu computador.
3. Descompacte o ZIP: no **Windows**, clique com o botão direito no arquivo e escolha **Extrair tudo**; no **Mac**, clique duas vezes no arquivo.
4. Abra a pasta que foi criada e confira se dentro dela estão o arquivo `SKILL.md` e a pasta `legislacao`. Se houver outra pasta com o mesmo nome dentro dela, use a pasta de dentro — é ela que vale.
5. Renomeie essa pasta para **`legislacao-reforma-tributaria`** (clique com o botão direito → **Renomear**). Esse nome exato é o que as IAs esperam encontrar.

Pronto. Agora escolha abaixo a IA que você já usa. Comece pela sua — não precisa instalar em todas.

| Se você usa… | Vá para… | Dificuldade |
|---|---|---|
| Claude (site ou aplicativo) | Opção 1 | ⭐ Fácil — envia um arquivo e pronto |
| ChatGPT | Opção 2 | ⭐ Fácil — cria um Projeto uma vez |
| Gemini | Opção 3 | ⭐ Fácil — cria um Gem uma vez |
| Ferramentas de programador (Claude Code, Cursor etc.) | Final desta seção | Para equipes de TI |

### Opção 1 — Claude (site ou aplicativo): o caminho mais direto

No Claude, a skill entra inteira, do jeito que foi feita.

1. Entre na sua conta em https://claude.ai
2. Abra **Settings** (Configurações) → **Capabilities** e ligue a opção de execução de código (**Code execution / Create and edit files**). Sem isso, o Claude não consegue ler os arquivos da skill.
3. Compacte a pasta `legislacao-reforma-tributaria` em ZIP: no **Windows**, clique com o botão direito na pasta → **Enviar para → Pasta compactada**; no **Mac**, clique com o botão direito → **Comprimir**. Atenção: compacte **a pasta**, não os arquivos soltos de dentro dela.
4. No Claude, abra **Customize → Skills**, clique em **+ → Create skill → Upload a skill** e selecione o ZIP que você acabou de criar.
5. Deixe o interruptor da skill **ligado**.

Para usar, abra uma conversa nova e pergunte normalmente, por exemplo: *“Quem tem direito ao cashback da Reforma Tributária? Cite o artigo da lei.”* O Claude percebe o assunto e consulta a legislação sozinho.

> Se o envio for recusado por causa do tamanho da descrição, peça ajuda a alguém de TI para encurtar o campo `description` no arquivo `SKILL.md` da sua cópia e repita o passo 3. É um ajuste de uma linha.

### Opção 2 — ChatGPT: crie um Projeto chamado “Reforma Tributária”

O ChatGPT não instala skills diretamente, mas o resultado prático é o mesmo: você cria um **Projeto**, coloca a legislação dentro dele e passa a perguntar sempre ali.

1. Entre no ChatGPT e crie um **Projeto** novo. Dê o nome **Reforma Tributária do Consumo**.
2. Dentro do projeto, adicione os arquivos da pasta `legislacao` (são 9 arquivos: os textos das leis e o `manifest.json`). Se o seu plano aceitar poucos arquivos, priorize estes cinco: `lc-214-2025.md`, `ec-132-2023.md`, `lc-227-2026.md`, `decreto-12955-2026.md` e `resolucao-cgibs-6-2026.md`.
3. Abra as instruções do projeto (menu **••• → Project settings → Instructions**) e cole o texto abaixo, exatamente como está:

```text
Você responde sobre a Reforma Tributária do consumo SOMENTE a partir dos arquivos deste projeto.
- Cite sempre a norma e o artigo (ex.: LC 214/2025, art. 18) e a data da versão registrada no manifest.json.
- Se a norma da pergunta não estiver nos arquivos, diga claramente que ela não está na coleção. Nunca responda de memória.
- Nunca calcule CBS, IBS ou Imposto Seletivo de cabeça: oriente o uso da Calculadora de Tributos da Receita Federal.
- Explique primeiro em linguagem simples; depois mostre o fundamento na lei.
- Lembre que a resposta é apoio à consulta e não substitui contador ou advogado.
```

4. Salve e passe a fazer suas perguntas **dentro desse projeto**. Fora dele, o ChatGPT não enxerga a legislação.

**Limitação honesta:** o ChatGPT lê trechos dos arquivos, não necessariamente o texto inteiro de uma vez. Por isso, confira sempre o artigo citado antes de decidir — e, quando a coleção for atualizada, envie os arquivos novos de novo (passo 2).

### Opção 3 — Gemini: crie um Gem chamado “Reforma Tributária”

No Gemini, o caminho equivalente é um **Gem**: um assistente personalizado que guarda as instruções e os arquivos. Em algumas contas, o menu já aparece como **Skills** — o passo a passo é o mesmo.

1. Entre em https://gemini.google.com
2. Abra **Settings → Gems → New Gem** (se a sua conta mostrar **Customize → Skills → Create**, use esse caminho).
3. Dê o nome **Reforma Tributária do Consumo** e cole, no campo de instruções, o mesmo texto do passo 3 da Opção 2 (ChatGPT), acima.
4. Em **Knowledge → Add files**, envie os arquivos da pasta `legislacao` (do seu computador ou do Google Drive). Se precisar priorizar, use os mesmos cinco arquivos indicados na Opção 2.
5. Salve e faça suas perguntas **dentro desse Gem**.

**Limitação honesta:** igual à do ChatGPT — leitura por trechos, atualização manual dos arquivos e uso restrito àquele Gem. Os nomes dos menus podem variar conforme o tipo da sua conta (pessoal ou de trabalho).

### Exemplos de perguntas do dia a dia

Copie, adapte para a sua realidade e pergunte. Pedir a citação do artigo ajuda a conferir a resposta:

- **Nota fiscal:** “A partir de quando vou precisar destacar CBS e IBS na nota fiscal? Cite o artigo da lei.”
- **Crédito:** “Compro insumos para a minha empresa. Posso aproveitar crédito de CBS e IBS sobre essas compras? Quais são as condições?”
- **Preço:** “Como a Reforma pode afetar o preço do que eu vendo? Explique em linguagem simples e, se precisar de cálculo, me oriente a usar a Calculadora da Receita Federal — não calcule de cabeça.”
- **Regime da empresa:** “Minha empresa está no Simples Nacional. O que muda para mim com o IBS e a CBS? Se a regra não estiver nos arquivos, diga que não está.”
- **Serviços e aluguel:** “Presto serviços / alugo imóveis. Existe regime específico para a minha atividade? Cite onde está na lei.”
- **Para o cliente:** “Explique o split payment como se fosse para um cliente leigo, em um parágrafo, e depois mostre o artigo que trata disso.”

### Cuidados importantes

- ⚖️ **Não substitui contador nem advogado.** A skill ajuda a consultar e entender a lei; decisões fiscais e jurídicas continuam precisando do profissional responsável.
- 🧮 **Cálculo é na Calculadora da Receita Federal.** Se alguma IA apresentar um valor de CBS/IBS “de cabeça”, desconfie e peça a orientação oficial.
- 📅 **Confira a data da versão.** A legislação ainda está mudando; a resposta deve citar a data registrada no `manifest.json`. Se a data estiver antiga, baixe a pasta atualizada e repita a instalação.
- 🔒 **Não cole dados sigilosos** (CPF, senhas, dados bancários de clientes) nas perguntas. Para entender a regra, quase nunca é preciso identificar ninguém.

### Para equipes de TI e desenvolvedores

As ferramentas abaixo leem a pasta da skill diretamente (padrão aberto Agent Skills). Em todos os casos, a pasta instalada se chama `legislacao-reforma-tributaria`, com `SKILL.md` na raiz e `legislacao/` ao lado — sem pasta extra no meio.

| Ferramenta | Onde instalar |
|---|---|
| Claude Code | `~/.claude/skills/` (pessoal) ou `.claude/skills/` (projeto) |
| GitHub Copilot / VS Code | `.github/skills/` (projeto) ou `~/.copilot/skills/` (pessoal) |
| Cursor | `.cursor/skills/` ou `.agents/skills/` (projeto); `~/.cursor/skills/` (pessoal) |
| Windsurf (Cascade) | `.windsurf/skills/` (workspace) ou `~/.codeium/windsurf/skills/` (global) |
| Codex (OpenAI) | `.agents/skills/` (projeto) ou `~/.agents/skills/` (pessoal) |
| Paperclip / agentes locais | Workspace do agente + referência nas instruções (abaixo) |

Exemplo (Claude Code, instalação pessoal — troque o caminho pelo da sua ferramenta):

```bash
git clone https://github.com/Kircinus/skill-reforma-tributaria-do-consumo.git \
  ~/.claude/skills/legislacao-reforma-tributaria
```

No Windows, o caminho pessoal do Claude Code é `%USERPROFILE%\.claude\skills\legislacao-reforma-tributaria`. Confira a instalação com `/skills` (Claude Code, Copilot e Codex) ou em **Customize → Skills** (Cursor); invoque pelo nome (`/legislacao-reforma-tributaria`, `$legislacao-reforma-tributaria` no Codex, `@legislacao-reforma-tributaria` no Windsurf) ou deixe a ferramenta carregar a skill quando o assunto combinar com a descrição. Copilot, Cursor e Windsurf também reconhecem `.agents/skills/` (e o Copilot, `.claude/skills/`), então uma única cópia pode atender várias ferramentas.

**Paperclip e outros agentes locais:** adaptadores baseados em Claude Code ou Codex leem a pasta direto no caminho de skills do adaptador. Para os demais agentes, copie a pasta para dentro do **workspace do agente** e referencie explicitamente nas instruções dele: “Para perguntas sobre a Reforma Tributária do consumo, leia e siga `legislacao-reforma-tributaria/SKILL.md` e responda a partir dos textos em `legislacao-reforma-tributaria/legislacao/`”. Sem descoberta automática, essa referência é indispensável.

**Atualizando:** quem instalou via `git clone` atualiza com `git pull` dentro da pasta da skill. Quem usa Claude.ai, ChatGPT ou Gemini repete o envio dos arquivos atualizados, como nos passos acima.

## Coleção incluída

| Arquivo | Norma |
|---|---|
| [`legislacao/ec-132-2023.md`](legislacao/ec-132-2023.md) | Emenda Constitucional nº 132, de 20 de dezembro de 2023 |
| [`legislacao/lc-214-2025.md`](legislacao/lc-214-2025.md) | Lei Complementar nº 214, de 16 de janeiro de 2025 (IBS, CBS e Imposto Seletivo) |
| [`legislacao/lc-227-2026.md`](legislacao/lc-227-2026.md) | Lei Complementar nº 227, de 13 de janeiro de 2026 (altera a LC 214/2025) |
| [`legislacao/decreto-12955-2026.md`](legislacao/decreto-12955-2026.md) | Decreto nº 12.955, de 29 de abril de 2026 (regulamento da CBS) |
| [`legislacao/resolucao-cgibs-6-2026.md`](legislacao/resolucao-cgibs-6-2026.md) | Resolução CGIBS nº 6, de 30 de abril de 2026 (regulamento do IBS) |
| [`legislacao/portaria-rfb-501-2024.md`](legislacao/portaria-rfb-501-2024.md) | Portaria RFB nº 501, de 20 de dezembro de 2024 |
| [`legislacao/portaria-rfb-549-2025.md`](legislacao/portaria-rfb-549-2025.md) | Portaria RFB nº 549, de 13 de junho de 2025 (**revogada** pela Portaria RFB nº 763/2026; texto histórico) |
| [`legislacao/portaria-rfb-763-2026.md`](legislacao/portaria-rfb-763-2026.md) | Portaria RFB nº 763, de 19 de novembro de 2026 (Piloto RTC-CBS vigente) |
| [`legislacao/portaria-conjunta-mf-cgibs-7-2026.md`](legislacao/portaria-conjunta-mf-cgibs-7-2026.md) | Portaria Conjunta MF/CGIBS nº 7, de 30 de abril de 2026 |
| [`legislacao/manifest.json`](legislacao/manifest.json) | Manifesto da coleção: origem, conversor, data de conversão e hash SHA-256 de cada arquivo |

## Procedência e vigência

O [`legislacao/manifest.json`](legislacao/manifest.json) é a referência de procedência da coleção: antes de responder, a skill confere de onde cada texto veio, quando foi convertido e qual é a versão em mãos — e **cita essa data de versão na resposta**.

> ⚠️ **Aviso de vigência:** a legislação da Reforma Tributária está em evolução (a LC 227/2026 já alterou vários artigos da LC 214/2025). Confira sempre se houve alteração posterior à data de conversão registrada no manifesto antes de usar uma citação para decisão. Esta skill é material de consulta e apoio — **não substitui** a leitura da norma oficial nem a orientação de contador ou advogado.

## Calculadora de Tributos da RFB (cálculo oficial)

Para calcular CBS, IBS e Imposto Seletivo de uma operação concreta, a skill **não monta a conta na mão nem inventa alíquota, CST, cClassTrib ou fundamentação**: usa a calculadora oficial da Receita Federal (LC 214/2025), que aplica as regras e tabelas oficiais. Existem duas formas oficiais, com o mesmo motor de cálculo:

### Simulador web piloto (sem instalar nada)

- **Endereço:** https://piloto-cbs.tributos.gov.br/servico/calculadora-consumo/calculadora/simulador-calculo
- Interface web aberta ao público em versão Beta desde 18/07/2025, indicada para simulação pontual, testes, capacitação e validação: informa-se a operação (local, data do fato gerador, NCM/NBS, CST + cClassTrib, base de cálculo) e o simulador mostra o cálculo com memória e base legal.
- É simulador piloto/Beta: o resultado serve para simular e validar, **não substitui a apuração oficial** nem o contador. Para uso programático ou em lote, use a API local — sem automatizar raspagem do simulador web.

### API local oficial (código aberto)

- **Repositório:** https://github.com/ReceitaFederal/calculadora-rtc-regime-regular — API REST que calcula CBS, IBS e Imposto Seletivo no regime geral, consulta as tabelas oficiais e gera/valida os grupos de tributação dos documentos fiscais eletrônicos. Publicação autorizada pela Portaria Cotec nº 342, de 12/11/2026, licença MIT.
- **Projetos irmãos:** `calculadora-rtc-simples-nacional` (Simples Nacional) e `calculadora-rtc-gerador-danfse` (DANFSe). Regime geral e Simples são calculadoras separadas.
- **Requisitos:** Java 25 ou superior (Spring Boot) e Git. O banco SQLite gerado é obrigatório: o perfil `offline` lê `./calculadora/db/calculadora-pro.db` e sem ele a aplicação não inicia.

```bash
git clone https://github.com/ReceitaFederal/calculadora-rtc-regime-regular.git
cd calculadora-rtc-regime-regular
mkdir -p ./calculadora/db
./mvnw flyway:migrate -Dflyway.configFiles=./flyway/flyway-pro.conf --batch-mode --errors
./mvnw spring-boot:run -Dspring-boot.run.profiles=offline
```

Endpoints principais (base `http://localhost:8080/api/calculadora`; Swagger em `http://localhost:8080/api/swagger-ui.html`, exemplos em `docs/exemplos.md` do repositório oficial):

| Uso | Endpoint |
|---|---|
| Cálculo da operação | `POST /regime-geral` |
| Cálculo com observabilidade (erros por item) | `POST /observabilidade/regime-geral` |
| Base de cálculo unificada NF-e/NFC-e e NFS-e | `POST /base-calculo/base-calculo-unificada`, `POST /base-calculo/base-calculo-unificada-nfse` |
| Gerar/validar XML dos grupos de tributação | `POST /xml/generate?tipo=nfe`, `POST /xml/validate` |
| CST, cClassTrib, fundamentações, NCM/NBS, alíquotas | `GET /dados-abertos/...` |

A lista completa, com esquemas e exemplos, está no Swagger e no `docs/exemplos.md` do repositório oficial; o [`SKILL.md`](SKILL.md) traz a tabela detalhada e as regras de uso — inclusive citar a versão/commit da calculadora em cada resposta de cálculo.

## Exemplos de perguntas

📋 **[EXEMPLOS.md](EXEMPLOS.md)** traz dezenas de perguntas prontas para copiar e colar, organizadas por tema do dia a dia (nota fiscal, crédito, preço, Simples Nacional, serviços, imóveis, cashback, split payment, prazos e cálculo) — incluindo o que **não** perguntar. Alguns exemplos:

- “Quem fixa a alíquota de referência da CBS e do IBS, e para quais anos?” → LC 214/2025, art. 18.
- “Quem tem direito ao cashback (devolução personalizada) e quais são os requisitos?” → LC 214/2025, arts. 112 e 113.
- “Como funciona o split payment na liquidação financeira?” → LC 214/2025, arts. 31 a 35.
- “Quais setores têm regime específico de IBS/CBS?” → LC 214/2025, Título V (combustíveis, serviços financeiros, planos de saúde, bens imóveis, cooperativas etc.).
- “Calcule a CBS e o IBS desta venda de R$ 10.000…” → a skill direciona para a Calculadora de Tributos da RFB, sem calcular de memória.

## Estrutura do repositório

```text
.
├── SKILL.md          # instruções da skill (frontmatter Agent Skills)
├── README.md         # este arquivo
├── EXEMPLOS.md       # perguntas prontas para copiar e colar, por tema
├── LICENSE           # MIT
├── assets/
│   └── banner.svg    # banner do repositório
└── legislacao/       # textos oficiais em Markdown + manifest.json
```

## Contribuição

Contribuições são bem-vindas, especialmente:

- **Atualização da coleção** — nova norma ou alteração: converta o texto oficial, atualize o `legislacao/manifest.json` (origem, conversor, data, hash SHA-256) e registre a mudança.
- **Correções de conversão** — tabelas, numeração de artigos e caracteres; cite a norma e o trecho.
- **Melhorias no `SKILL.md`** — regras de resposta, exemplos e orientações da calculadora.

Abra uma *issue* descrevendo a proposta ou envie um *pull request*. Ao atualizar um texto da coleção, guarde a versão anterior ou registre o hash antigo, para que citações antigas continuem rastreáveis.

## Licença

[MIT](LICENSE) — use, copie e adapte, mantendo o aviso de copyright. Os textos das normas são documentos oficiais públicos; a licença cobre a organização desta skill e os arquivos do repositório.

---

<p align="center">
  Feito pela <strong>Kircinus</strong> · Skill para agentes de IA sobre a Reforma Tributária do consumo
</p>
