---
name: legislacao-reforma-tributaria
description: Lê e responde sobre a legislação da Reforma Tributária do consumo a partir dos textos oficiais em Markdown, com conversão em massa de PDF, DOCX e HTML, e orienta o cálculo de IBS, CBS e Imposto Seletivo pela Calculadora de Tributos da Receita Federal, sem calcular de memória. Use quando o usuário perguntar sobre a legislação da Reforma Tributária, um artigo ou norma específica, pedir cálculo de tributo da reforma, ou a conversão de documentos jurídicos para Markdown.
metadata:
  version: "1.1.0"
---

# Legislação da Reforma Tributária em Markdown

## Coleção incluída

Esta skill acompanha, na pasta `legislacao/` ao lado deste `SKILL.md`, os textos oficiais das normas da Reforma Tributária do consumo convertidos para Markdown. É a partir desses arquivos — e não da memória do modelo — que as respostas devem ser construídas:

| Arquivo | Norma |
|---|---|
| `legislacao/ec-132-2023.md` | Emenda Constitucional nº 132, de 20 de dezembro de 2023 |
| `legislacao/lc-214-2025.md` | Lei Complementar nº 214, de 16 de janeiro de 2025 (IBS, CBS e Imposto Seletivo) |
| `legislacao/lc-227-2026.md` | Lei Complementar nº 227, de 13 de janeiro de 2026 (altera a LC 214/2025) |
| `legislacao/decreto-12955-2026.md` | Decreto nº 12.955, de 29 de abril de 2026 (regulamento da CBS) |
| `legislacao/resolucao-cgibs-6-2026.md` | Resolução CGIBS nº 6, de 30 de abril de 2026 (regulamento do IBS) |
| `legislacao/portaria-rfb-501-2024.md` | Portaria RFB nº 501, de 20 de dezembro de 2024 |
| `legislacao/portaria-rfb-549-2025.md` | Portaria RFB nº 549, de 13 de junho de 2025 (**revogada** pela Portaria RFB nº 763/2026; mantida como texto histórico) |
| `legislacao/portaria-rfb-763-2026.md` | Portaria RFB nº 763, de 19 de novembro de 2026 (Piloto RTC-CBS vigente; revoga as Portarias RFB nº 549/2025 e nº 596/2025) |
| `legislacao/portaria-conjunta-mf-cgibs-7-2026.md` | Portaria Conjunta MF/CGIBS nº 7, de 30 de abril de 2026 |
| `legislacao/manifest.json` | Manifesto da coleção: origem oficial, conversor, data de conversão e hash SHA-256 de cada arquivo |

Antes de responder qualquer pergunta sobre a legislação, consulte primeiro o `legislacao/manifest.json`: ele diz de onde cada texto veio (fonte oficial), quando foi convertido e qual é a versão em mãos. Cite essa data de versão ao responder (por exemplo, "texto da LC 214/2025 na versão convertida em 2026-12-10, conforme o manifesto") e avise se a coleção pode estar desatualizada em relação a alterações posteriores. Se a norma perguntada não estiver na tabela acima, diga que ela não faz parte da coleção em vez de responder de memória.

## Encontrar a legislação vigente

- Leia a lista de marcos regulatórios no portal da Receita Federal antes de responder qualquer pergunta sobre a reforma.

- Trate como vigentes a Emenda Constitucional 132 de 2023, a Lei Complementar 214 de 2025, a Lei Complementar 227 de 2026, o Decreto 12955 de 2026 e a Resolução CGIBS 6 de 2026.

- Verifique se houve alteração posterior antes de citar um artigo, pois a Lei Complementar 227 de 2026 já alterou vários artigos da Lei Complementar 214 de 2025.

- Cite sempre a norma, o artigo e a data da versão consultada, e diga quando a versão pode estar desatualizada.

## Converter documentos em massa para Markdown

- Converta PDFs com o Docling, pois ele preserva layout, tabelas e ordem de leitura e aplica OCR em páginas escaneadas.

- Converta DOCX e HTML com o Pandoc, pois ele preserva títulos, listas e tabelas desses formatos.

- Use o MarkItDown apenas como alternativa para HTML e páginas web, pois ele perde a estrutura de tabelas em PDFs e não faz OCR.

- Rode a conversão em lote por pasta, pule arquivos cujo hash não mudou e registre cada resultado em um manifesto com origem, conversor, data e status.

- Valide cada Markdown gerado com a checagem de artigos, tabelas e contagem de páginas antes de publicar.

## Responder a partir da legislação

- Responda apenas com o que está nos arquivos Markdown listados na seção "Coleção incluída" (pasta `legislacao/`), conferindo antes o `legislacao/manifest.json`, e diga quando a resposta não está na legislação coletada.

- Transcreva o artigo citado com sua numeração original e explique o trecho em linguagem simples depois da citação.

- Avise quando a regra citada só vale a partir de uma data futura, como a cobrança da CBS em 2027 ou a extinção do ICMS e do ISS em 2033.

- Nunca invente um artigo, uma alíquota ou uma data que não esteja nos arquivos.

## Manter a coleção atualizada

- Verifique o portal da Receita Federal uma vez por mês por novas normas e alterações.

- Converta apenas os arquivos novos ou alterados e registre a mudança no manifesto e no changelog do repositório.

- Guarde a versão anterior do Markdown antes de substituir um arquivo, para que uma citação antiga continue rastreável.

## Calculadora de Tributos da RFB (cálculo oficial)

Para **calcular** CBS, IBS e Imposto Seletivo de uma operação, não calcule de memória nem monte a conta na mão: use a Calculadora de Tributos oficial da Receita Federal (LC 214/2025), que aplica as regras e tabelas oficiais e devolve memória de cálculo e fundamentação legal. A legislação desta skill explica a regra; a calculadora executa o cálculo. Nunca invente alíquota, CST, cClassTrib ou fundamentação — consulte as tabelas oficiais pelos endpoints de dados abertos abaixo.

Existem duas formas oficiais, com o mesmo motor de cálculo:

### 1. Simulador web piloto (sem instalar nada)

- Endereço: https://piloto-cbs.tributos.gov.br/servico/calculadora-consumo/calculadora/simulador-calculo
- Interface web (computador, celular ou tablet), aberta ao público em versão Beta desde 18/07/2025, antes restrita aos participantes do piloto da CBS.
- Indicado para simulação pontual, testes, capacitação e validação por contribuintes, contadores e consultores: informa-se a operação (local, data do fato gerador, NCM/NBS, CST + cClassTrib, base de cálculo) e o simulador mostra o cálculo com memória e base legal.
- É simulador piloto/Beta: o resultado serve para simular e validar, não substitui a apuração oficial nem o contador. Para uso programático ou em lote, use a API local abaixo — não automatize raspagem do simulador web.
- Conferência visual em 19/12/2026: a página carrega como "Tributação sobre Consumo / Ambiente de Produção Restrita", título "Regime Regular e Simples Nacional", com seções Dados da Operação (data do fato gerador, local UF/município, documento fiscal), Fornecedor, Adquirente e Item da Operação (CST, cClassTrib, base de cálculo) e área de Resultado Total. Na tela inicial não aparecem as palavras "Beta"/"piloto" nem aviso explícito de não substituição da apuração oficial — a ressalva acima segue valendo. Versão exibida no rodapé: V0074 - 1.7.3-a286b4b3 - APR.

### 2. API local oficial (código aberto no GitHub)

- Repositório: https://github.com/ReceitaFederal/calculadora-rtc-regime-regular — API REST que calcula CBS, IBS e Imposto Seletivo no regime geral, consulta as tabelas oficiais e gera/valida os grupos de tributação dos documentos fiscais eletrônicos.
- Publicação autorizada pela Portaria Cotec nº 342, de 12/11/2026 (DOU de 13/11/2026), licença MIT. A Portaria registra hashes das versões iniciais e deixa claro que a publicação não implica garantia de suporte técnico nem efeito normativo do código.
- Projetos irmãos: `calculadora-rtc-simples-nacional` (Simples Nacional) e `calculadora-rtc-gerador-danfse` (DANFSe). Regime regular e Simples são calculadoras separadas — não use a do regime geral para operação do Simples.
- Requisitos: Java 25 ou superior (Spring Boot), Git; o Maven Wrapper baixa o Maven na primeira execução. O banco SQLite gerado é obrigatório: o perfil `offline` lê `./calculadora/db/calculadora-pro.db` (somente leitura) e sem ele a aplicação não inicia.

Como subir localmente (resumo do README oficial; confira sempre o README da versão clonada):

```bash
git clone https://github.com/ReceitaFederal/calculadora-rtc-regime-regular.git
cd calculadora-rtc-regime-regular
mkdir -p ./calculadora/db
./mvnw flyway:migrate -Dflyway.configFiles=./flyway/flyway-pro.conf --batch-mode --errors
./mvnw spring-boot:run -Dspring-boot.run.profiles=offline
# ou: ./mvnw clean package && java -Dspring.profiles.active=offline -jar target/api-regime-geral.jar
```

Endpoints principais (base `http://localhost:8080/api/calculadora`; Swagger em `http://localhost:8080/api/swagger-ui.html`, exemplos em `docs/exemplos.md` do repositório):

| Uso | Endpoint |
|---|---|
| Cálculo da operação (falha inteira no primeiro erro) | `POST /regime-geral` |
| Cálculo com observabilidade (erros por item) | `POST /observabilidade/regime-geral` |
| Descrição de código de erro | `GET /observabilidade/erros?codigo=` |
| Base de cálculo unificada NF-e/NFC-e | `POST /base-calculo/base-calculo-unificada` |
| Base de cálculo unificada NFS-e | `POST /base-calculo/base-calculo-unificada-nfse` |
| Gerar XML dos grupos de tributação | `POST /xml/generate?tipo=nfe` |
| Validar XML contra o XSD | `POST /xml/validate` |
| CST e classificações tributárias (cClassTrib) | `GET /dados-abertos/situacoes-tributarias/cbs-ibs`, `GET /dados-abertos/classificacoes-tributarias` |
| Fundamentações legais | `GET /dados-abertos/fundamentacoes-legais` |
| NCM e NBS | `GET /dados-abertos/ncm`, `GET /dados-abertos/nbs` |
| Alíquotas de referência | `GET /dados-abertos/aliquota-uniao`, `/aliquota-uf`, `/aliquota-municipio` |

Regras de uso nesta skill:

- Pergunta de cálculo de operação concreta: rode a calculadora (API local, se disponível; simulador web para simulação pontual) e apresente o resultado com a memória de cálculo dela, citando a versão/commit da calculadora usado e a data da consulta.
- Alíquota, CST, cClassTrib, NCM/NBS e fundamentação: consulte os endpoints `dados-abertos` em vez de responder de memória; se a calculadora não estiver disponível, diga isso e limite-se ao que está nos textos da coleção, sem inventar número.
- A calculadora calcula a partir dos dados informados; ela não decide enquadramento nem substitui a leitura da norma — combine o resultado com o artigo correspondente da coleção.
- Registre a versão/commit usado em cada resposta de cálculo, como se registra a data de versão dos textos no manifesto.

## Available connectors

- Use the agent's own tool or connector search to find a matching integration when one is needed.

- If nothing fits, look on the web for a maintained API or MCP server and set it up, or build a custom connector.

## Websites

- [Principais Marcos Regulatórios](https://www.gov.br/receitafederal/pt-br/acesso-a-informacao/acoes-e-programas/reforma-tributaria-do-consumo/legislacao/principais-marcos-regulatorios) for the official list of current tax reform legislation. Open it first to confirm which laws are in force and read the linked texts.

## Alternatives for better results

- Quando a pergunta for sobre o regulamento, leia o Decreto 12955 de 2026 para a CBS e a Resolução CGIBS 6 de 2026 para o IBS em vez da lei complementar.

- Quando o usuário pedir o texto original de um artigo, mostre o trecho convertido e indique a norma e a data da versão.
