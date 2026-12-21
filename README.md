# Skill para Reforma Tributária do Consumo

Skill em padrão aberto (Agent Skills) sobre a Reforma Tributária do
consumo, com duas frentes:

1. **Legislação em Markdown** — responde a partir dos textos oficiais
   incluídos na pasta `legislacao/` — EC 132/2023, LC 214/2025,
   LC 227/2026, Decreto 12.955/2026, Resolução CGIBS 6/2026 e
   portarias correlatas — citando norma, artigo e data da versão
   registrada no `legislacao/manifest.json`. Também orienta a
   conversão em massa de PDF, DOCX e HTML jurídicos para Markdown.
2. **Calculadora oficial da RFB** — orienta o cálculo de CBS, IBS e
   Imposto Seletivo pela Calculadora de Tributos da Receita Federal,
   em vez de calcular de memória: a legislação explica a regra, a
   calculadora executa o cálculo e devolve memória de cálculo e
   fundamentação legal.

Instalação, procedência da coleção e aviso de vigência: ver o
[README do repositório](../README.md). Copie esta pasta inteira
(incluindo `legislacao/`) para o diretório de skills da sua
ferramenta.

## Coleção incluída

Os textos oficiais convertidos para Markdown ficam na pasta
`legislacao/`, ao lado do `SKILL.md`:

| Arquivo | Norma |
|---|---|
| `legislacao/ec-132-2023.md` | Emenda Constitucional nº 132, de 20 de dezembro de 2023 |
| `legislacao/lc-214-2025.md` | Lei Complementar nº 214, de 16 de janeiro de 2025 (IBS, CBS e Imposto Seletivo) |
| `legislacao/lc-227-2026.md` | Lei Complementar nº 227, de 13 de janeiro de 2026 (altera a LC 214/2025) |
| `legislacao/decreto-12955-2026.md` | Decreto nº 12.955, de 29 de abril de 2026 (regulamento da CBS) |
| `legislacao/resolucao-cgibs-6-2026.md` | Resolução CGIBS nº 6, de 30 de abril de 2026 (regulamento do IBS) |
| `legislacao/portaria-rfb-501-2024.md` | Portaria RFB nº 501, de 20 de dezembro de 2024 |
| `legislacao/portaria-rfb-549-2025.md` | Portaria RFB nº 549, de 13 de junho de 2025 |
| `legislacao/portaria-conjunta-mf-cgibs-7-2026.md` | Portaria Conjunta MF/CGIBS nº 7, de 30 de abril de 2026 |
| `legislacao/manifest.json` | Manifesto da coleção: origem oficial, conversor, data de conversão e hash SHA-256 de cada arquivo |

O `manifest.json` é a referência de procedência: antes de responder,
a skill confere de onde cada texto veio, quando foi convertido e qual
é a versão em mãos, e cita essa data de versão na resposta. Norma
que não está na coleção é declarada ausente, em vez de respondida de
memória.

## Calculadora de Tributos da RFB (cálculo oficial)

Para calcular CBS, IBS e Imposto Seletivo de uma operação concreta,
a skill não monta a conta na mão nem inventa alíquota, CST,
cClassTrib ou fundamentação: usa a calculadora oficial da Receita
Federal (LC 214/2025), que aplica as regras e tabelas oficiais.
Existem duas formas oficiais, com o mesmo motor de cálculo:

### Simulador web piloto (sem instalar nada)

- Endereço:
  https://piloto-cbs.tributos.gov.br/servico/calculadora-consumo/calculadora/simulador-calculo
- Interface web aberta ao público em versão Beta desde 18/07/2025,
  indicada para simulação pontual, testes, capacitação e validação:
  informa-se a operação (local, data do fato gerador, NCM/NBS,
  CST + cClassTrib, base de cálculo) e o simulador mostra o cálculo
  com memória e base legal.
- É simulador piloto/Beta: o resultado serve para simular e validar,
  não substitui a apuração oficial nem o contador. Para uso
  programático ou em lote, use a API local — sem automatizar
  raspagem do simulador web.
- Conferência visual em 19/12/2026: a página carrega como "Tributação sobre Consumo / Ambiente de Produção Restrita", título "Regime Regular e Simples Nacional", com seções Dados da Operação (data do fato gerador, local UF/município, documento fiscal), Fornecedor, Adquirente e Item da Operação (CST, cClassTrib, base de cálculo) e área de Resultado Total. Na tela inicial não aparecem as palavras "Beta"/"piloto" nem aviso explícito de não substituição da apuração oficial — a ressalva acima segue valendo. Versão exibida no rodapé: V0074 - 1.7.3-a286b4b3 - APR.

### API local oficial (código aberto)

- Repositório:
  https://github.com/ReceitaFederal/calculadora-rtc-regime-regular —
  API REST que calcula CBS, IBS e Imposto Seletivo no regime geral,
  consulta as tabelas oficiais e gera/valida os grupos de tributação
  dos documentos fiscais eletrônicos.
- Publicação autorizada pela Portaria Cotec nº 342, de 12/11/2026
  (DOU de 13/11/2026), licença MIT. A Portaria deixa claro que a
  publicação não implica garantia de suporte técnico nem efeito
  normativo do código.
- Projetos irmãos: `calculadora-rtc-simples-nacional` (Simples
  Nacional) e `calculadora-rtc-gerador-danfse` (DANFSe). Regime
  geral e Simples são calculadoras separadas.
- Requisitos: Java 25 ou superior (Spring Boot) e Git. O banco
  SQLite gerado é obrigatório: o perfil `offline` lê
  `./calculadora/db/calculadora-pro.db` e sem ele a aplicação não
  inicia.

Como subir localmente (resumo; confira sempre o README da versão
clonada):

```bash
git clone https://github.com/ReceitaFederal/calculadora-rtc-regime-regular.git
cd calculadora-rtc-regime-regular
mkdir -p ./calculadora/db
./mvnw flyway:migrate -Dflyway.configFiles=./flyway/flyway-pro.conf --batch-mode --errors
./mvnw spring-boot:run -Dspring-boot.run.profiles=offline
```

Endpoints principais (base `http://localhost:8080/api/calculadora`;
Swagger em `http://localhost:8080/api/swagger-ui.html`, exemplos em
`docs/exemplos.md` do repositório):

| Uso | Endpoint |
|---|---|
| Cálculo da operação | `POST /regime-geral` |
| Cálculo com observabilidade (erros por item) | `POST /observabilidade/regime-geral` |
| Base de cálculo unificada NF-e/NFC-e e NFS-e | `POST /base-calculo/base-calculo-unificada`, `POST /base-calculo/base-calculo-unificada-nfse` |
| Gerar/validar XML dos grupos de tributação | `POST /xml/generate?tipo=nfe`, `POST /xml/validate` |
| CST, cClassTrib, fundamentações, NCM/NBS, alíquotas | `GET /dados-abertos/...` |

A lista completa, com esquemas e exemplos, está no Swagger e no
`docs/exemplos.md` do repositório oficial; o `SKILL.md` desta skill
traz a tabela detalhada e as regras de uso — inclusive citar a
versão/commit da calculadora em cada resposta de cálculo, como se
cita a data de versão dos textos no manifesto.
