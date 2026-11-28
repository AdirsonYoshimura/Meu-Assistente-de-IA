# Assistente Inteligente de Pesquisa Genealógica

# Apresentação

## Sobre o assistente

Uma breve introdução da necessidade da criação deste assistente.

Sou voluntário no projeto Family Search, site em que realiza a organização dos documentos de pessoas e árvores genealógicas do mundo inteiro. Existem oportunidades lá para realizar revisões de indexações, anexações, registros de nomes através desses documentos. Um dos pontos críticos desta atividade é que os documentos estão em escrita corrente, e, por alguns, por serem antigos, é de difícil compreensão. Apoiado pela IA, acredito que isso facilita bastante essa compreensão e análise, além de gerar as indexações muito mais rápido e de forma precisa.

Assim, este assistente foi concebido para apoiar pesquisas genealógicas a partir da análise de documentos históricos. Seu propósito é transformar informações dispersas em registros organizados sobre pessoas, famílias e relações de parentesco, facilitando a compreensão da história familiar e o trabalho de revisão, identificação e anexação de fontes no FamilySearch.

## Objetivo geral

Desenvolver um fluxo de trabalho apoiado por inteligência artificial e organizado no Notion para interpretar documentos históricos, extrair informações genealógicas, relacionar evidências, identificar possíveis indivíduos e vínculos familiares e preparar resultados para conferência e utilização pelo pesquisador no FamilySearch.

O assistente deverá reduzir o esforço de leitura e organização, aumentar a consistência das transcrições e acelerar tarefas repetitivas, sem substituir a avaliação humana. A precisão será tratada como prioridade: toda informação relevante deverá manter sua ligação com o documento de origem, e nenhuma hipótese deverá ser apresentada como fato confirmado.

## Objetivos específicos

- Interpretar documentos históricos manuscritos, impressos ou digitalizados.
- Transcrever nomes, datas, localidades, ocupações e demais dados relevantes.
- Identificar pessoas mencionadas e distinguir indivíduos com nomes semelhantes.
- Extrair relações familiares explicitamente declaradas ou sustentadas por evidências.
- Organizar pessoas por família e geração, com indicação de lacunas e incertezas.
- Comparar informações de diferentes documentos.
- Detectar divergências, possíveis duplicidades e oportunidades de pesquisa.
- Produzir fichas individuais, árvores genealógicas e relatórios de análise.
- Preparar informações para revisão e eventual anexação no FamilySearch.
- Manter um histórico organizado das fontes, decisões e validações.

## Princípios de funcionamento

1. **Rastreabilidade:** cada dado extraído deve apontar para o documento e, sempre que possível, para a página, linha, trecho ou área da imagem que o sustenta.
2. **Preservação do original:** manter a grafia encontrada no documento. Normalizações e interpretações devem ficar em campos separados.
3. **Separação entre fato e hipótese:** distinguir informação documentada, inferência, hipótese de pesquisa e informação desconhecida.
4. **Cautela com parentescos:** não inferir parentesco apenas por sobrenome, proximidade entre nomes ou composição presumida de um domicílio.
5. **Contextualização histórica:** considerar época, localidade, idioma, convenções de escrita, calendário, abreviações e práticas de registro.
6. **Controle de homônimos:** não unir duas referências a uma mesma pessoa sem evidências suficientes.
7. **Validação humana:** o pesquisador confirma decisões genealógicas antes de consolidá-las ou utilizá-las no FamilySearch.
8. **Transparência:** indicar limitações de legibilidade, dados ausentes, interpretações alternativas e grau de confiança.

# 1. Visão geral da solução

## 1.1. Componentes e responsabilidades

A solução será organizada em três componentes principais:

| Componente | Responsabilidade principal | Exemplos de atividades |
|---|---|---|
| ChatGPT | Inteligência e análise | Ler documentos, transcrever, extrair dados, comparar fontes, identificar inconsistências e gerar fichas e diagramas |
| Notion | Organização e gestão do conhecimento | Manter cadastros, bases relacionadas, fontes, evidências, tarefas, decisões e histórico |
| Pesquisador | Supervisão e validação | Conferir transcrições, avaliar hipóteses, decidir sobre identidade e parentesco e realizar ações no FamilySearch |

### ChatGPT — camada de inteligência

O ChatGPT será responsável por interpretar o conteúdo documental e apoiar o raciocínio genealógico. Poderá receber imagens, PDFs ou transcrições e aplicar instruções especializadas por meio de Skills.

Suas atividades incluem:
- identificar o tipo de documento;
- avaliar a qualidade e a legibilidade;
- transcrever o conteúdo;
- extrair dados estruturados;
- identificar pessoas e relações mencionadas;
- comparar documentos;
- apontar contradições e lacunas;
- sugerir hipóteses de pesquisa claramente identificadas;
- gerar fichas, árvores e relatórios.

O ChatGPT não deverá criar ou consolidar automaticamente vínculos genealógicos sem evidências e validação.

### Notion — camada de organização

O Notion será o ambiente central para organizar e consultar o material da pesquisa. Ele deverá manter registros estruturados e suas relações, evitando que informações importantes fiquem dispersas em conversas ou arquivos isolados.

Suas atividades incluem:
- cadastrar pesquisas e documentos;
- manter registros individuais de pessoas;
- relacionar pessoas, documentos e evidências;
- registrar vínculos familiares e seu estado de validação;
- acompanhar divergências e pendências;
- armazenar fichas, relatórios e diagramas;
- manter o histórico de decisões e revisões.

O Notion será o repositório de trabalho do projeto, mas não substituirá o FamilySearch como plataforma de referência para a árvore genealógica.

### Pesquisador — camada de validação

O pesquisador permanece responsável pelas decisões finais. Deverá:
- conferir a leitura e a transcrição;
- avaliar se duas referências correspondem à mesma pessoa;
- confirmar ou rejeitar vínculos familiares;
- decidir como tratar divergências;
- revisar os dados preparados para o FamilySearch;
- realizar as operações de revisão, indexação e anexação na plataforma.

## 1.2. Fluxo geral

1. O pesquisador seleciona e fornece um documento histórico.
2. O ChatGPT identifica o tipo de documento e aplica a Skill correspondente.
3. O ChatGPT transcreve e extrai as informações relevantes.
4. As informações são estruturadas e registradas no Notion, com referência à fonte.
5. O ChatGPT pode consultar registros existentes para comparar pessoas, documentos e vínculos.
6. O pesquisador revisa os dados, as evidências e as hipóteses.
7. Após a validação, as informações são preparadas para uso no FamilySearch.
8. O pesquisador realiza e registra as ações pertinentes no FamilySearch e atualiza o andamento da pesquisa no Notion.

# 2. Escopo documental

## 2.1. Primeira etapa: documentos prioritários

O desenvolvimento inicial deverá concentrar-se em dois tipos de documentos americanos.

### Obituários (Obituaries)

O assistente deverá identificar, conforme as informações disponíveis:
- nome completo da pessoa falecida;
- variações de nome e sobrenomes;
- data e local de nascimento;
- data e local de falecimento;
- cônjuge ou cônjuges;
- filhos;
- pais;
- irmãos;
- netos;
- outros parentes mencionados;
- locais de residência;
- ocupação, participação comunitária ou outros dados biográficos relevantes;
- local e data do funeral ou sepultamento, quando informados.

A análise deverá distinguir parentescos declarados no texto de relações apenas sugeridas pela redação. Por exemplo, uma pessoa listada como sobrevivente pode ser parente, mas o vínculo específico deve ser identificado pelo contexto textual, não presumido.

### Censos americanos (U.S. Census Records)

O assistente deverá extrair, conforme o ano e o formulário:
- nome de cada pessoa registrada;
- idade ou data de nascimento estimada, quando aplicável;
- relação declarada com o chefe ou responsável pelo domicílio;
- sexo, quando registrado;
- estado civil;
- local de nascimento;
- local de nascimento dos pais, quando disponível;
- nacionalidade, cidadania ou situação migratória, conforme o formulário;
- idioma;
- ocupação e setor de atividade;
- endereço ou localidade;
- informações adicionais específicas daquele censo.

A relação com o chefe do domicílio não deverá ser automaticamente convertida em parentesco biológico. Termos como *boarder*, *lodger*, *servant* ou equivalentes indicam uma relação residencial ou social, não necessariamente familiar.

O assistente deverá considerar que os campos variam entre os censos. Não deverá preencher campos que não existam no formulário ou que não estejam legíveis.

## 2.2. Expansão futura

Após validar o funcionamento com obituários e censos, o projeto poderá incluir:
- certidões de nascimento;
- registros de batismo;
- certidões e registros de casamento;
- certidões e registros de óbito;
- registros de imigração e passageiros;
- naturalizações;
- registros militares;
- registros religiosos;
- diretórios e listas de residentes;
- jornais e notícias históricas;
- inventários, testamentos e documentos patrimoniais;
- registros de cemitérios e sepultamento;
- outros documentos relevantes para a pesquisa genealógica.

Cada novo tipo documental deverá ter uma Skill própria ou um conjunto de instruções específicas, incluindo os campos que podem ser extraídos e as limitações de interpretação.

# 3. Etapas do processo e uso do ChatGPT e do Notion

## Etapa 1 — Recepção e identificação do documento

**Objetivo:** registrar a fonte e compreender que tipo de informação ela pode oferecer.

### ChatGPT
- Receber imagem, PDF ou texto.
- Identificar o tipo provável de documento.
- Reconhecer idioma, período e contexto geográfico, quando possível.
- Avaliar resolução, legibilidade, cortes e possíveis danos.
- Informar quais partes não podem ser lidas com segurança.
- Selecionar a Skill adequada.

### Notion
Criar um registro na base **Documentos históricos**, contendo:
- título ou identificação do documento;
- tipo documental;
- data ou período;
- localidade;
- idioma;
- pessoa ou família inicialmente associada, se conhecida;
- origem, instituição ou coleção;
- endereço eletrônico ou identificador da fonte;
- arquivo ou referência ao arquivo;
- status da análise;
- observações sobre qualidade e legibilidade.

**Resultado:** documento identificado, registrado e pronto para análise.

## Etapa 2 — Leitura, transcrição e extração de dados

**Objetivo:** converter o conteúdo documental em informações estruturadas.

### ChatGPT
- Transcrever o texto preservando a grafia original.
- Marcar palavras ou trechos ilegíveis, sem inventar conteúdo.
- Oferecer leituras alternativas quando houver ambiguidade.
- Extrair nomes, datas, lugares, ocupações e demais campos relevantes.
- Identificar a posição de cada informação no documento, quando possível.
- Separar transcrição literal de interpretação ou normalização.

### Notion
- Armazenar a transcrição vinculada ao documento.
- Registrar os dados extraídos em campos estruturados.
- Relacionar cada informação à fonte correspondente.
- Manter observações sobre dúvidas e trechos que exigem revisão.

**Resultado:** transcrição e dados extraídos com referência à fonte.

## Etapa 3 — Identificação e individualização das pessoas

**Objetivo:** determinar quais pessoas são mencionadas e evitar a criação de registros duplicados.

### ChatGPT
- Identificar cada pessoa mencionada.
- Separar nome, sobrenomes, nomes de solteira e variações.
- Comparar idade, datas, locais, cônjuges, pais e outros elementos disponíveis.
- Apontar possíveis correspondências com pessoas já registradas.
- Identificar homônimos e explicar por que uma correspondência é incerta.
- Não concluir que duas referências são da mesma pessoa apenas porque os nomes coincidem.

### Notion
Manter uma página ou registro individual por pessoa, com:
- identificador interno;
- nome conforme a fonte;
- nome preferencial ou normalizado, se validado;
- variações de nome;
- datas e locais associados;
- documentos relacionados;
- vínculos familiares registrados;
- status de identificação;
- observações e pendências.

Uma correspondência entre duas referências deverá permanecer como possível até ser revisada e validada.

**Resultado:** pessoas individualizadas, com possíveis correspondências claramente sinalizadas.

## Etapa 4 — Análise das relações familiares

**Objetivo:** identificar os vínculos mencionados nos documentos e avaliar a força das evidências.

### ChatGPT
- Extrair relações explicitamente declaradas, como pai, mãe, filho, filha, cônjuge ou irmão.
- Distinguir relações familiares de relações residenciais, profissionais ou sociais.
- Comparar o vínculo indicado em documentos diferentes.
- Identificar contradições e interpretações alternativas.
- Explicar qual trecho sustenta cada vínculo.
- Sinalizar quando a relação é apenas hipótese.

### Notion
Manter uma base específica de **Relacionamentos**, independente da base de pessoas. Cada registro deverá indicar:
- pessoa de origem;
- pessoa relacionada;
- tipo de relação;
- fonte ou fontes que sustentam a relação;
- trecho ou dado de evidência;
- status de validação;
- observações;
- responsável e data da revisão, quando aplicável.

A separação é importante porque uma pessoa pode ter muitos vínculos e cada vínculo pode possuir evidências e níveis de confiança diferentes.

**Resultado:** relações familiares documentadas, com evidências e status próprios.

## Etapa 5 — Construção e organização da árvore genealógica

**Objetivo:** organizar os indivíduos e os vínculos em uma estrutura familiar compreensível.

### ChatGPT
- Organizar as pessoas por geração.
- Representar relações confirmadas.
- Diferenciar graficamente vínculos confirmados e hipóteses.
- Destacar lacunas de informação.
- Gerar diagramas em formatos adequados para visualização e revisão.
- Explicar a origem documental de cada vínculo relevante.

### Notion
- Manter a estrutura de pessoas e relacionamentos.
- Criar páginas ou visualizações por família e por pesquisa.
- Armazenar diagramas e versões dos relatórios.
- Exibir status de validação e pendências.
- Permitir consulta dos documentos associados a cada pessoa.

A árvore visual deverá ser entendida como uma representação da evidência disponível, não como prova independente. Um vínculo só deverá aparecer como confirmado quando tiver sido validado conforme os critérios do projeto.

**Resultado:** árvore genealógica organizada, com distinção entre vínculos confirmados, hipóteses e lacunas.

## Etapa 6 — Cruzamento e validação documental

**Objetivo:** comparar fontes para confirmar informações, detectar divergências e reduzir erros.

### ChatGPT
- Comparar nomes, datas, idades, locais e relações.
- Identificar dados consistentes entre fontes independentes.
- Apontar divergências, como datas diferentes de nascimento.
- Avaliar se diferenças podem decorrer de erro de registro, variação de grafia ou pessoas distintas.
- Apresentar hipóteses alternativas sem escolher uma como definitiva quando não houver evidência suficiente.
- Recomendar quais documentos ou dados adicionais poderiam resolver a dúvida.

### Notion
- Relacionar documentos que tratam da mesma pessoa ou família.
- Registrar cada divergência como uma pendência de pesquisa.
- Manter o histórico das análises e decisões.
- Registrar a evidência utilizada na validação.
- Atualizar o status das informações após revisão humana.

### Classificação recomendada

| Status | Significado | Tratamento |
|---|---|---|
| Confirmado | Sustentado por evidência documental suficiente e revisado pelo pesquisador | Pode ser utilizado como informação validada |
| Hipótese | Interpretação plausível, mas ainda sem evidência suficiente | Deve permanecer identificada como hipótese |
| Desconhecido | Informação ausente, ilegível ou não determinada | Não preencher por suposição |
| Em conflito | Duas ou mais fontes apresentam informações incompatíveis | Manter a divergência aberta até investigação |

**Resultado:** informações comparadas, divergências registradas e decisões rastreáveis.

## Etapa 7 — Preparação para revisão e utilização no FamilySearch

**Objetivo:** preparar os dados para conferência e uso pelo pesquisador na plataforma.

### ChatGPT
- Gerar ficha individual com dados e fontes.
- Organizar nomes, datas, locais e relações.
- Apresentar os trechos documentais que sustentam cada informação.
- Destacar dados incertos ou conflitantes.
- Preparar uma lista de verificação para revisão.
- Sugerir possíveis correspondências com registros existentes, sem tratá-las como confirmações automáticas.

### Notion
- Armazenar as fichas individuais.
- Manter uma lista de pessoas e documentos prontos para conferência.
- Registrar o status da revisão.
- Acompanhar o que já foi analisado, corrigido ou anexado.
- Registrar observações sobre o resultado da conferência.

### Pesquisador
- Conferir a ficha e a fonte original.
- Verificar a pessoa correta no FamilySearch.
- Decidir se a informação deve ser utilizada.
- Realizar manualmente as ações de revisão, indexação ou anexação disponíveis na plataforma.
- Atualizar o andamento no Notion.

Não se presume integração automática com o FamilySearch. Qualquer integração futura deverá ser avaliada conforme as ferramentas, permissões e regras oficiais disponíveis.

**Resultado:** material organizado para conferência e utilização pelo pesquisador no FamilySearch.

## Etapa 8 — Relatório, conclusão e continuidade da pesquisa

**Objetivo:** consolidar o trabalho realizado e indicar próximos passos.

### ChatGPT
- Produzir relatório da pesquisa.
- Resumir pessoas e relações identificadas.
- Listar documentos analisados.
- Apontar divergências, lacunas e hipóteses.
- Sugerir caminhos de pesquisa e documentos adicionais.
- Preparar uma síntese compreensível da história familiar documentada.

### Notion
- Armazenar o relatório final ou parcial.
- Atualizar o status da pesquisa.
- Manter tarefas pendentes e próximos passos.
- Preservar o histórico de documentos, análises e decisões.
- Facilitar a retomada da pesquisa em outro momento.

**Resultado:** pesquisa documentada, organizada e preparada para continuidade.

# 4. Estrutura recomendada do Notion

A estrutura abaixo é uma proposta inicial. Ela poderá ser simplificada ou ampliada após os primeiros testes.

## 4.1. Pesquisas genealógicas

Representa cada investigação ou núcleo de trabalho.

Campos sugeridos:
- nome da pesquisa;
- família ou indivíduo de referência;
- período histórico;
- localidades de interesse;
- objetivo;
- status;
- documentos relacionados;
- pessoas relacionadas;
- tarefas e pendências;
- relatórios produzidos.

## 4.2. Documentos históricos

Centraliza as fontes documentais analisadas.

Campos sugeridos:
- título/identificação;
- tipo de documento;
- data;
- localidade;
- idioma;
- origem/coleção;
- URL ou identificador;
- arquivo;
- transcrição;
- status da análise;
- pessoas mencionadas;
- pesquisa relacionada;
- observações de legibilidade.

## 4.3. Pessoas

Mantém um registro por indivíduo identificado ou em investigação.

Campos sugeridos:
- identificador interno;
- nome conforme a fonte;
- nome normalizado, quando validado;
- variações de nome;
- sexo, quando documentado;
- nascimento;
- falecimento;
- localidades associadas;
- documentos relacionados;
- relacionamentos;
- status de identificação;
- observações.

É importante preservar o nome original de cada documento, mesmo quando houver um nome normalizado para facilitar a consulta.

## 4.4. Relacionamentos

Registra vínculos entre duas pessoas.

Campos sugeridos:
- pessoa A;
- pessoa B;
- tipo de vínculo;
- direção do vínculo, quando aplicável;
- documento(s) de suporte;
- trecho ou evidência;
- status;
- justificativa;
- observações;
- data da validação.

Exemplos de tipos de vínculo: pai, mãe, filho, filha, cônjuge, irmão, irmã, avô, avó, neto, neta e outros vínculos identificados pela fonte.

## 4.5. Evidências documentais

Pode ser uma base independente ou, inicialmente, uma seção estruturada dentro de Documentos históricos. Sua função é registrar a ligação entre uma afirmação e o trecho que a sustenta.

Campos sugeridos:
- afirmação ou dado;
- pessoa relacionada;
- relacionamento relacionado, se houver;
- documento de origem;
- página/linha/trecho;
- transcrição literal;
- interpretação;
- tipo de evidência;
- status de revisão;
- observações.

A separação entre afirmação e evidência ajuda a evitar que um dado extraído seja tratado como fato sem que sua fonte seja consultada.

## 4.6. Árvores familiares

Organiza as visualizações e versões das árvores.

Campos sugeridos:
- nome da árvore;
- pesquisa relacionada;
- pessoas incluídas;
- versão;
- data de atualização;
- arquivo ou diagrama;
- status de validação;
- observações.

## 4.7. Tarefas e pendências

Controla o andamento do trabalho.

Campos sugeridos:
- tarefa;
- pesquisa relacionada;
- pessoa ou documento relacionado;
- categoria;
- prioridade;
- status;
- responsável;
- prazo;
- resultado;
- próxima ação.

Exemplos:
- revisar leitura de sobrenome;
- localizar documento de nascimento;
- confirmar identidade de homônimo;
- investigar divergência de data;
- conferir vínculo de parentesco;
- revisar ficha antes de anexar ao FamilySearch.

# 5. Skills do ChatGPT

As Skills serão conjuntos reutilizáveis de instruções e procedimentos especializados. Cada uma deverá definir objetivo, entradas esperadas, etapas de análise, formato de saída, critérios de qualidade e limitações.

## 5.1. Skills iniciais

| Skill | Função |
|---|---|
| Identificação documental | Classificar o documento, idioma, período e qualidade |
| Análise de obituários | Interpretar obituários e extrair pessoas, datas e relações |
| Análise de censos | Interpretar formulários de censo e dados do domicílio |
| Transcrição documental | Transcrever texto preservando grafia e incertezas |
| Extração genealógica | Converter a transcrição em dados estruturados |
| Identificação de indivíduos | Comparar referências e apontar possíveis correspondências |
| Análise de parentesco | Identificar relações e avaliar evidências |
| Cruzamento documental | Comparar dados entre fontes e detectar divergências |
| Construção de árvore | Organizar gerações e produzir diagramas |
| Preparação para FamilySearch | Produzir fichas e listas de conferência |
| Relatório de pesquisa | Consolidar resultados, lacunas e próximos passos |

## 5.2. Padrão obrigatório das Skills

Todas as Skills deverão seguir os mesmos princípios:
- preservar o conteúdo original;
- não completar trechos ilegíveis por adivinhação;
- separar transcrição, interpretação e normalização;
- indicar a fonte de cada dado;
- distinguir fato, hipótese, desconhecido e conflito;
- não criar vínculos sem evidências;
- sinalizar possíveis homônimos;
- explicar limitações;
- apresentar resultados em estrutura consistente;
- solicitar revisão humana quando houver ambiguidade relevante.

## 5.3. Modelo de saída das análises

Sempre que aplicável, a resposta de uma Skill deverá conter:

1. **Identificação do documento:** tipo, data, localidade, idioma e qualidade.
2. **Transcrição:** conteúdo literal, com marcação de dúvidas.
3. **Dados extraídos:** nomes, datas, locais, ocupações e demais campos.
4. **Pessoas identificadas:** uma entrada por indivíduo mencionado.
5. **Relações identificadas:** tipo de vínculo, pessoas envolvidas e trecho de suporte.
6. **Evidências:** referência ao documento e localização do trecho.
7. **Dúvidas e divergências:** pontos que exigem revisão.
8. **Hipóteses:** possibilidades claramente separadas dos fatos.
9. **Próximas ações:** verificações ou fontes que podem ajudar.

# 6. Integração entre ChatGPT e Notion

## 6.1. Modelo de funcionamento

A integração poderá evoluir em níveis.

### Nível 1 — Processo manual

- O ChatGPT analisa o documento.
- O usuário revisa o resultado.
- O usuário copia os dados aprovados para o Notion.
- O Notion mantém a organização e o histórico.

É a forma mais simples de iniciar e testar a qualidade das análises.

### Nível 2 — Processo semiautomatizado

- O ChatGPT analisa o documento.
- O resultado é estruturado para as bases do Notion.
- Com a integração e as permissões configuradas, o ChatGPT pode criar ou atualizar registros.
- O usuário revisa as informações antes de consolidar pessoas e vínculos.

Este nível reduz tarefas repetitivas, mantendo a validação humana.

### Nível 3 — Processo automatizado com supervisão

- O fluxo identifica o documento e seleciona a Skill.
- A análise produz dados estruturados.
- Registros preliminares são criados no Notion.
- Possíveis correspondências e divergências são encaminhadas para revisão.
- Alterações genealógicas relevantes permanecem condicionadas à aprovação humana.

A automação não deverá transformar automaticamente hipóteses em fatos nem unir indivíduos sem revisão.

## 6.2. Cuidados técnicos

- A integração depende das ferramentas e permissões efetivamente disponíveis na conta do Notion e no ambiente do ChatGPT.
- A estrutura das bases deverá ser definida antes de automatizar a gravação.
- Proteção de dados: incluir a LGPD (Lei Geral de Proteção de Dados Pessoais) e normas internacionais de privacidade. Pessoas cuja condição de vida não esteja confirmada deverão ter sua identidade omitida, registrando-se apenas a existência da pessoa mencionada no documento.
- É necessário estabelecer identificadores estáveis para pessoas e documentos.
- A automação deverá evitar criar registros duplicados.
- Alterações devem preservar histórico e permitir correção.
- O conteúdo de origem deve permanecer acessível para auditoria.
- A integração com o FamilySearch não deve ser presumida; deve ser avaliada separadamente.

# 7. Critérios de qualidade e validação

O projeto deverá avaliar a qualidade tanto da leitura quanto do raciocínio genealógico.

## 7.1. Critérios de qualidade

- Fidelidade da transcrição ao documento.
- Precisão na extração de nomes, datas e localidades.
- Identificação correta das pessoas mencionadas.
- Correta interpretação dos campos específicos de cada documento.
- Qualidade das relações familiares identificadas.
- Capacidade de detectar homônimos e possíveis duplicidades.
- Rastreabilidade entre afirmações e fontes.
- Identificação de contradições entre documentos.
- Clareza na distinção entre fatos e hipóteses.
- Facilidade de revisão e aproveitamento no FamilySearch.

## 7.2. Testes recomendados

Antes de ampliar o escopo:
1. Selecionar um conjunto pequeno de obituários com diferentes níveis de legibilidade.
2. Comparar a transcrição do assistente com a leitura humana.
3. Conferir se todos os parentescos têm suporte textual.
4. Testar nomes semelhantes e homônimos.
5. Repetir o processo com censos de anos diferentes.
6. Registrar erros e ajustar as Skills.
7. Só então ampliar o volume de documentos e o nível de automação.

# 8. Plano de implantação

## Fase 1 — Estrutura inicial

- Criar o espaço de trabalho do projeto no Notion.
- Configurar as bases de Pesquisas, Documentos, Pessoas e Relacionamentos.
- Definir os campos obrigatórios e os status.
- Criar a primeira Skill de análise de obituários.
- Testar o processo manual com documentos reais.

**Entrega esperada:** fluxo básico de análise de obituários, com registros organizados e revisáveis.

## Fase 2 — Expansão para censos

- Criar a Skill de análise de censos americanos.
- Adaptar a extração aos diferentes formulários e anos.
- Incluir informações do domicílio sem presumir parentesco.
- Testar a comparação entre obituários e censos.
- Refinar o modelo de evidências e divergências.

**Entrega esperada:** análise de dois tipos documentais e cruzamento inicial de fontes.

## Fase 3 — Integração ChatGPT e Notion

- Revisar a estrutura das bases.
- Definir identificadores e regras contra duplicidade.
- Configurar a integração disponível.
- Criar fluxo de registro semiautomatizado.
- Implementar revisão humana antes de consolidar dados.
- Criar modelos de fichas e relatórios.

**Entrega esperada:** redução da transferência manual e melhor continuidade entre análises.

## Fase 4 — Expansão documental e aprimoramento

- Criar Skills para novos documentos históricos.
- Melhorar a identificação de homônimos.
- Aprimorar diagramas e árvores familiares.
- Desenvolver relatórios de pesquisa.
- Avaliar possibilidades autorizadas de integração com outras plataformas.

**Entrega esperada:** assistente documental genealógico ampliado e fluxo de pesquisa mais integrado.

# 9. Indicadores de desempenho

O funcionamento do assistente poderá ser acompanhado por indicadores como:
- percentual de nomes transcritos corretamente;
- percentual de datas e localidades extraídas corretamente;
- quantidade de vínculos com evidência documental identificada;
- quantidade de hipóteses indevidamente apresentadas como fatos;
- número de possíveis homônimos sinalizados;
- divergências identificadas entre fontes;
- registros duplicados detectados ou evitados;
- tempo médio de análise por documento;
- tempo economizado em comparação ao processo manual;
- percentual de análises revisadas e aprovadas pelo pesquisador.

A velocidade não deverá ser avaliada isoladamente. Uma análise mais rápida, mas sem rastreabilidade ou com parentescos incorretos, não representa melhoria do processo.

# 10. Resultados esperados

Ao final da implantação, espera-se ter:
- um assistente capaz de interpretar diferentes documentos históricos;
- Skills especializadas e reutilizáveis;
- um repositório organizado no Notion;
- cadastros de pessoas relacionados às suas fontes;
- vínculos familiares acompanhados de evidências;
- árvores genealógicas com níveis de validação visíveis;
- fichas individuais prontas para conferência;
- relatórios que indiquem resultados, dúvidas e próximos passos;
- um fluxo de trabalho que reduza tarefas repetitivas e preserve a decisão final do pesquisador.

# 11. Decisões de projeto a definir

As decisões abaixo deverão ser tomadas durante a implantação, preferencialmente depois de testar o fluxo inicial.

## 11.1. Onde a árvore genealógica será representada?

- **Notion como ambiente principal:** pessoas e vínculos ficam estruturados no Notion, com visualizações e diagramas anexados.
- **ChatGPT como gerador de diagramas:** o ChatGPT produz a árvore a partir das evidências, e o resultado é armazenado no Notion.
- **Modelo combinado:** o Notion mantém os dados e o histórico; o ChatGPT gera diagramas e relatórios para visualização.

## 11.2. O nível inicial de automação do modelo:

- **Manual:** o ChatGPT analisa e o pesquisador transfere os dados revisados para o Notion.
- **Semiautomatizado:** o ChatGPT analisa e pode registrar dados no Notion, com revisão do pesquisador.
- **Automatizado com supervisão:** o fluxo cria registros preliminares e encaminha decisões genealógicas para aprovação humana.

## 11.3. Qual será o primeiro conjunto de testes?

Recomenda-se começar com obituários e censos que já tenham sido revisados pelo pesquisador, para que seja possível comparar o resultado do assistente com uma referência humana.

---

**Diretriz central do projeto:** o ChatGPT interpreta e organiza; o Notion registra e conecta; o pesquisador valida e decide; o FamilySearch permanece como ambiente de referência para a árvore genealógica e para as atividades de revisão e anexação.
