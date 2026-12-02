# Centro Inteligente de Monitoramento de Ativos Rodoviários

**Challenge Motiva + FIAP 2026 · Sprint 1 · Pesquisa e proposta do CMA**

Qual equipamento deve receber a primeira visita de manutenção? Na simulação desta Sprint, uma câmera emite 18 avisos e continua entregando imagens. Um painel de mensagens emite apenas dois alarmes, mas passa metade do dia acima da temperatura de referência. O CMA dá prioridade ao painel e mostra ao operador os dados que justificam a decisão.

**Equipe** · Renan Queiroz Ramos

| Integrante | RM |
|---|---|
| Renan Queiroz Ramos | 574959 |

| Frente | Aprofundamento escolhido | Resultado |
|---|---|---|
| 1 · Contexto e problema | A · Análise de equipamentos | Cinco famílias de ativos, seus sinais de falha e o efeito sobre o serviço |
| 2 · Base técnica e dados | C · Modelagem de indicadores | Índice de saúde de 0 a 100, com memória de cálculo e cinco casos simulados |
| 3 · Arquitetura e decisão | A · Diagnóstico e priorização | Matriz de risco, fila de atendimento e histórico da recomendação |

## 1. O problema de manutenção

O Centro de Controle Operacional (CCO) acompanha a rodovia e coordena atendimentos. A Carta de Serviços da Motiva AutoBan descreve o uso de câmeras para acompanhar o tráfego, de painéis para informar os motoristas e de telefones de emergência para acionar o socorro. Ao planejar a manutenção, o CMA identifica quais desses recursos apresentam sinais de degradação e o que a perda de cada um significaria para o trecho. O enunciado descreve registros dispersos em sistemas e planilhas. Uma identidade comum por ativo permite relacionar uma medição à ocorrência, à inspeção e ao reparo correspondente. (Fontes 1 e 2.)

### O que observar em cada equipamento

As funções operacionais têm como referência a Motiva e o programa de exploração publicado pela ANTT. As falhas e os sinais abaixo são hipóteses de engenharia para a simulação. (Fontes 2 e 3.)

| Equipamento e função | Falha possível | Evidência que o CMA procuraria | Efeito sobre a operação |
|---|---|---|---|
| **CFTV** · câmera que permite ao CCO verificar uma ocorrência | Imagem congelada ou fora de foco, mesmo com a câmera conectada | Avanço do horário dos quadros, nitidez em relação à referência para a luz da cena e verificação visual | O operador pode perder a confirmação visual de uma faixa bloqueada |
| **PMV** · painel que comunica desvios, obras e ocorrências | Aquecimento da controladora ou falha de módulos luminosos | Temperatura interna, retorno de exibição e inspeção de legibilidade | Um aviso de desvio pode chegar ilegível ao motorista no ponto de decisão |
| **SAT** · sistema que mede fluxo e velocidade por faixa | Sensor desalinhado ou perda de um canal de contagem | Presença do relatório por faixa e diferença frente a uma contagem independente do mesmo intervalo | Uma fila pode parecer menor, atrasando a avaliação do congestionamento |
| **SCA** · estação que informa condições meteorológicas | Desvio gradual de um sensor ou interrupção na transmissão | Idade da leitura, comparação com sensor de referência e inspeção de calibração | O CCO perde parte da evidência local para emitir um aviso de neblina ou chuva |
| **Callbox** · telefone de emergência para solicitar auxílio | Bateria degradada ou falha no canal de áudio | Tensão sob carga de teste, autoteste do canal e resultado de chamada de teste coordenada | O usuário pode precisar de outro meio para pedir socorro |

Uma contagem nula do SAT pode corresponder a uma pista vazia. A inspeção ganha fundamento quando o SAT aponta zero e uma fonte independente registra passagem na mesma faixa e no mesmo horário. Do mesmo modo, uma estação meteorológica pode comunicar uma condição extrema e continuar saudável. A medição do ambiente e a integridade do sensor merecem verificações distintas.

### Quando intervir

| Estratégia | O que dispara a ação | Exemplo no CMA |
|---|---|---|
| Corretiva | Perda da função constatada | Restaurar o áudio de um Callbox após a confirmação da falha e testar o retorno |
| Preventiva | Prazo de calendário ou uso acumulado | Limpar a lente de uma câmera na inspeção periódica prevista |
| Preditiva | Evolução de uma variável de condição que antecede a falha | Investigar o aquecimento recorrente de um PMV enquanto a mensagem ainda é exibida |

O acompanhamento contínuo pode revelar o intervalo entre os primeiros indícios e a perda de serviço. Esse intervalo permite planejar uma visita e verificar se a intervenção recuperou a função. O histórico das ordens de serviço também mostra quais alertas anteciparam defeitos e quais consumiram tempo sem confirmação. As três estratégias podem coexistir no mesmo ativo. (Fonte 4.)

## 2. Dados e cálculo da saúde

### Cadastro, histórico e consulta

| Registro | Campos principais | Uso |
|---|---|---|
| Ativo | ID estável, tipo, modelo, rodovia, km, sentido, latitude e longitude, data de instalação, função, alternativa disponível, classe de impacto e justificativa com vigência | Localizar o equipamento e recuperar a criticidade que valia na data de cada decisão |
| Telemetria | ID do ativo, origem e ID do evento, instante da medição e do recebimento, unidade, teste funcional, sinal técnico, validade | Calcular cobertura, falhas de serviço observadas e sinais de degradação |
| Ocorrência | ID, ativo, família do alarme, severidade, abertura, encerramento, fonte, evidências e confirmação humana | Reunir repetições de um mesmo episódio e distinguir informação de defeito |
| Inspeção e manutenção | Ordem de serviço (OS), ativo, datas, responsável, intervenção, diagnóstico de campo, início e fim da indisponibilidade e teste de retorno | Recuperar o resultado da visita e o tempo de restabelecimento |
| Avaliação | Ativo, fim da janela, versão da regra, entradas e evidências, cobertura, índice, condição, impacto, prioridade, ação e decisão do operador | Reproduzir a recomendação e consultar revisões |

Uma tabela de ativos e tabelas de histórico ligadas pelo ID preservam a sequência dos fatos. No processamento de um lote, um dicionário associa cada ID ao cadastro. Uma lista ordenada pelo instante da medição permite localizar o início de um período por busca binária e percorrer apenas o trecho de interesse. Na base relacional, um índice composto por ativo e instante atende a essa mesma consulta. A fila ordena por prioridade, falha confirmada, maior impacto e, por fim, ID do ativo. (Fonte 5.)

A ingestão confere o par origem e ID do evento antes de inserir uma leitura. Uma retransmissão entra uma única vez. Uma correção posterior preserva o registro anterior, informa o motivo e gera uma revisão das avaliações afetadas. A função de validação verifica horário, unidade e identificação. Em seguida, um laço percorre os intervalos de cada ativo e acumula os contadores. As funções de cálculo e classificação aplicam as condições abaixo à mesma janela. O horário de medição determina a janela. O de recebimento permite explicar atrasos.

### Índice de Saúde (IS) de 0 a 100

O piloto considera ativos previstos para operar continuamente. Cada janela de 24 horas contém 96 intervalos de 15 minutos. Um intervalo válido contém uma observação funcional e outra técnica utilizáveis, vinculadas ao ativo. Um diagnóstico válido pode registrar que o serviço falhou. Se chegam várias observações do mesmo intervalo, conserva-se o pior estado confirmado de cada sinal e o intervalo conta uma vez.

| Variável | Como obter |
|---|---|
| `n` | Quantidade de intervalos válidos, entre 0 e 96 |
| `f` | Intervalos válidos em que o teste indicou falha da função principal, entre 0 e `n` |
| `d` | Intervalos válidos em que o sinal técnico ficou fora da referência, entre 0 e `n` |
| `e` | Episódios de alarme técnico acionável abertos na janela. Repetições do mesmo ativo e tipo de alarme até seu encerramento contam uma vez. Avisos informativos ficam no histórico |
| `Q` | Cobertura da janela em porcentagem, dada por `100 × n / 96` |

**Qualidade mínima.** O cálculo requer `Q ≥ 80%` (ao menos 77 intervalos), última leitura válida há no máximo 30 minutos e fonte de alarmes com coleta confirmada. O coletor registra explicitamente quando não houve alarmes. Se algum requisito falhar, o painel apresenta **dados insuficientes** e a idade da última leitura. Uma falha atual confirmada por fonte independente segue para atendimento mesmo durante a lacuna.

| Componente, em pontos | Cálculo | Interpretação |
|---|---|---|
| `A` · disponibilidade observada | `100 × (1 − f/n)` | Parcela dos intervalos avaliáveis em que a função passou no teste |
| `T` · estabilidade técnica | `100 × (1 − d/n)` | Parcela dos intervalos avaliáveis com o sinal técnico dentro da referência |
| `R` · recorrência | `100 × (1 − mín(e, 4)/4)` | Cada novo episódio reduz a parcela de recorrência até o quarto episódio |

**IS = 0,50 × A + 0,30 × T + 0,20 × R.** Metade do peso representa a função entregue ao usuário. A estabilidade pesa 30% para que um precursor possa aparecer antes da pane. Os 20% restantes capturam a repetição de episódios. O limite de quatro impede que um equipamento muito ruidoso domine a fila. Os intervalos podem contar em `f` e em `d` quando há evidência de ambos. Como os sinais podem ter a mesma causa, os pesos precisam ser confrontados com os achados de campo.

Para reproduzir `d`, o ensaio adota referências fictícias por família. Para CFTV, nitidez abaixo de 70% da referência de cena sob iluminação comparável. Para PMV, controladora acima de 65 °C. Para SAT, diferença superior a 20% frente à contagem de referência sincronizada, quando esta é positiva. Com referência zero, só há discrepância se o SAT contar veículos. Para SCA, diferença de temperatura acima de 3 °C em relação ao sensor de referência. Para Callbox com bateria nominal de 12 V, tensão abaixo de 11,8 V sob a carga de teste definida no cenário. Referências, pesos e limites são hipóteses acadêmicas a calibrar por modelo, fabricante e histórico de inspeções.

### Ensaio com cinco ativos

O arquivo contém 25 registros agregados, cinco dias por ativo, em um trecho fictício chamado Via Escola. Cada linha representa as 24 horas anteriores ao horário de fechamento, em UTC−3. Avisos brutos e episódios acionáveis aparecem em colunas distintas. O conjunto permite refazer o gráfico e as decisões. [Dados simulados em CSV](dados/janelas-simuladas.csv)

**Janela encerrada em 30/11/2026 às 12h**

| Ativo | Avisos brutos | n | f | d | e | Q | IS anterior | IS atual |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| CFTV-01 | 18 | 96 | 0 | 0 | 0 | 100% | 100 | **100** |
| PMV-02 | 2 | 96 | 0 | 48 | 2 | 100% | 90 | **75** |
| SAT-03 | 4 | 96 | 12 | 48 | 1 | 100% | 75 | **73,8** |
| SCA-04 | 0 | 60 | 0 | 0 | 0 | 62,5% | 95 | **Indisponível** |
| CBX-05 (Callbox) | 9 | 96 | 48 | 64 | 4 | 100% | 60 | **35** |

No **PMV-02**, o teste de exibição passou nos 96 intervalos. Em 48, a temperatura superou 65 °C. Os dois episódios produziram `A = 100`, `T = 50` e `R = 50`. Logo, `IS = 50 + 15 + 10 = 75`. No SAT, o cálculo resulta em 73,75. O painel exibe uma casa decimal quando necessário e as regras usam o valor integral do cálculo. No SCA, a última leitura tinha 90 minutos. A falta de cobertura impede interpretar o zero na coluna de alarmes.

## 3. Arquitetura e decisão de manutenção

![Arquitetura do CMA. Telemetria, cadastro e ordens de serviço passam pela ingestão e pelo histórico. O motor calcula saúde e prioridade, o CCO revisa a recomendação e a manutenção devolve ao histórico o resultado da inspeção.](docs/arquitetura-cma.png)

O protótipo receberá arquivos CSV de telemetria, inventário e intervenções. A ingestão valida, associa e consolida os registros. A base histórica preserva os eventos e a configuração que valia em cada avaliação. O motor consulta a janela atual e a anterior, calcula os indicadores e grava a recomendação com a versão da regra. O painel recupera essa avaliação. O operador pode aceitar a ação, adiá-la ou alterar a prioridade com justificativa. O fechamento da OS devolve causa, intervenção e resultado do teste ao histórico.

### Da condição técnica à prioridade

**Condição.** Com dados suficientes, o ativo é **normal** para IS ≥ 80, **em atenção** para 50 ≤ IS < 80 e **crítico** para IS < 50. Uma perda funcional atual confirmada por um teste independente ou pelo CCO classifica o ativo como crítico, mesmo com uma média diária alta. Quando disponível, o IS calculado continua visível com a indicação dessa confirmação.

**Evidência de falha ou degradação.** O CMA calcula a diferença `Δ = IS atual − IS de 24 h antes` apenas entre fechamentos válidos, com a mesma versão de cálculo. Uma queda de pelo menos 10 pontos significa `Δ ≤ −10`. As regras são aplicadas na ordem abaixo. Esse nível é ordinal e sua relação com a probabilidade de falha depende de validação com ocorrências reais.

| Nível | Critério |
|---|---|
| **L3 · forte** | Condição crítica, ou condição em atenção com queda de pelo menos 10 pontos |
| **L2 · moderada** | Demais ativos em atenção, ou ativo normal com queda de pelo menos 10 pontos |
| **L1 · baixa** | Demais ativos normais |

Se faltar o fechamento anterior, a condição atual determina o nível e a tendência fica indisponível. A criticidade operacional representa o **impacto da perda da função naquele trecho**. O responsável pelo cadastro registra a alternativa de cobertura e a justificativa. **C1, baixa**, indica que uma alternativa equivalente está disponível. **C2, média**, indica cobertura parcial ou resposta mais lenta. **C3, alta**, indica função essencial naquele contexto e ausência de alternativa adequada. Uma mudança no trecho exige rever o cadastro e registrar sua vigência.

| Evidência × impacto | C1 · baixo | C2 · médio | C3 · alto |
|---|---|---|---|
| L1 · baixa | P4 | P4 | P4 |
| L2 · moderada | P3 | P3 | P2 |
| L3 · forte | P3 | P2 | P1 |

- **P1 · priorizar atendimento.** O CCO aciona a manutenção de plantão, verifica a necessidade de contingência e registra a decisão.
- **P2 · programar intervenção.** A liderança de manutenção reserva a primeira janela viável do turno e confirma a cobertura alternativa quando aplicável.
- **P3 · inspecionar.** A equipe verifica o sinal ou a coleta na ronda técnica e registra o que encontrou.
- **P4 · monitorar.** O CMA mantém a rotina e reavalia na janela seguinte.

**Exceções, em ordem de precedência.** Uma perda funcional atual confirmada recebe P1 com impacto C3 e P2 com C1 ou C2. A regra vale mesmo sem IS. Na ausência dessa confirmação, dados insuficientes geram verificação da coleta, P2 para C3 e P3 para C1 ou C2. Apenas as avaliações restantes passam pela matriz. Uma OS aberta acompanha as atualizações do mesmo incidente até que um teste documente o retorno. Os prazos de ação aqui descritos são parâmetros do piloto.

### Fila resultante e rastreabilidade

| Ordem | Ativo e condição | Evidência e impacto no trecho simulado | Recomendação |
|---:|---|---|---|
| 1 | **PMV-02 · atenção** | Δ = −15, L3/C3. Único painel antes do desvio temporário | **P1.** Verificar a controladora e a legibilidade com o CCO enquanto o painel ainda exibe mensagens |
| 2 | **CBX-05 · crítico** | IS 35, falha de áudio confirmada, C2. Há outro canal de socorro verificado no trecho | **P2.** Programar reparo do áudio, verificar a bateria e repetir o teste de chamada |
| 3 | **SAT-03 · atenção** | Δ = −1,25, L2/C2. Outra estação fornece contagem parcial | **P3.** Comparar a contagem por faixa com uma amostra independente e inspecionar o sensor |
| 4 | **SCA-04 · dados insuficientes** | Q = 62,5% e leitura antiga, C2. Há observação meteorológica parcial em outro ponto | **P3.** Verificar a coleta e obter uma observação independente antes de concluir sobre o sensor |
| 5 | **CFTV-01 · normal** | IS 100, L1/C2. A câmera vizinha cobre parte da área | **P4.** Manter a observação. Os 18 avisos informativos não abriram episódio técnico |

No registro simulado `AV-PMV02-20261130-12`, a regra `v1.0` aponta para a janela do PMV-02, os episódios térmicos `PMV-T01` e `PMV-T02`, a queda de 90 para 75 e o cadastro C3 vigente. O operador pode abrir a avaliação, examinar a justificativa e vincular uma OS. A passagem de C3 para C2, caso um painel alternativo passe a cobrir o desvio, mudaria a indicação para **P2** com os mesmos sinais. O registro original continuaria explicando a decisão tomada no turno anterior.

### Painel operacional

![Painel simulado em 30 de novembro. O PMV cai de 100 para 75 em cinco dias. Um gráfico compara a saúde dos ativos e um mapa esquemático localiza os cinco por quilômetro.](docs/painel-simulado.png)

| Pergunta do gestor | Visualização e interação previstas |
|---|---|
| Onde atuar primeiro? | Fila com prioridade, condição, justificativa, responsável e situação da OS. Selecionar uma linha abre evidências, versão da regra e decisão do operador |
| O ativo vem piorando? | Série diária de IS com limites de classe e marcações de inspeção. Uma lacuna interrompe a linha. O detalhe mostra disponibilidade, estabilidade e recorrência |
| Como comparar equipamentos? | Barras de IS com a mesma escala de 0 a 100, horário de atualização e cobertura. Um ativo sem dados aparece com rótulo próprio |
| Que trecho depende dele? | Mapa por latitude e longitude com ID, km, sentido, prioridade e alternativa de cobertura. O esboço usa um corredor fictício referenciado por km. Os filtros de trecho, família, prioridade e período atualizam as vistas em conjunto |

### Papel da análise computacional e da IA

Na primeira versão, as regras explícitas permitem que a manutenção refaça uma decisão com papel e calculadora. A contribuição preditiva vem da mudança dos sinais ao longo do tempo. Uma etapa posterior poderá estimar a chance de falha funcional nos sete dias seguintes a uma avaliação. As entradas seriam a evolução do IS, a recorrência dos episódios e o tempo desde a última intervenção. O alvo viria da falha confirmada e datada em uma OS.

O primeiro experimento compararia o modelo às regras desta Sprint. O treino usaria períodos anteriores e o teste usaria períodos posteriores. Uma separação de sete dias entre os dois conjuntos evitaria que o horizonte de um rótulo de treino invadisse o período de teste. A comparação mediria falhas antecipadas, alertas sem confirmação por ativo/mês e antecedência em dias. Os cinco casos simulados servem para conferir a lógica. A avaliação de desempenho preditivo depende de um histórico de falhas reais e de revisão técnica. A decisão operacional e a aprovação da OS cabem ao responsável pelo atendimento. (Fonte 6.)

## 4. Plano da Sprint 2

| Ordem | Funcionalidade e tecnologia | Como verificar a entrega |
|---:|---|---|
| 1 | Importar inventário e observações simuladas com Python e CSV. Persistir os registros em SQLite, que permite testar o piloto em um único computador | Recuperar cada ativo por ID e data. Reimportar um lote preserva a quantidade de registros. Um evento inválido fica identificado |
| 2 | Implementar agregação, IS, qualidade e tendência em funções Python. Verificar as fronteiras com pytest | Reproduzir os cinco casos. Conferir IS 50 e 80, queda de 10 pontos, 76 e 77 intervalos válidos e última leitura aos 30 e 31 minutos |
| 3 | Implementar a matriz, as exceções e o histórico de avaliações e OS em SQLite | Reproduzir a fila publicada. Simular falha confirmada durante uma lacuna. Manter a avaliação anterior ao revisar a criticidade |
| 4 | Montar o painel em Streamlit, com Plotly para a série e as barras e uma camada de pontos para o mapa | Filtrar o trecho, abrir o PMV pelo mapa e recuperar a mesma decisão no gráfico e na fila. Exibir a lacuna do SCA |
| 5 | Revisar os casos com uma pessoa que represente a operação e registrar ajustes em uma nova versão da regra | Explicar a prioridade do PMV, conferir a influência de uma cobertura alternativa e rastrear uma OS do alerta até o teste de retorno |

A entrega prevista para a Sprint 2 é uma demonstração reproduzível do caminho entre entrada, recomendação e resultado da visita. O painel e os indicadores desta Sprint são uma proposta acadêmica com dados simulados. Os parâmetros operacionais precisam de validação da equipe e da concessionária antes de qualquer aplicação em campo.

**Uso de IA nesta Sprint.** Houve apoio de IA na pesquisa das referências, na organização do texto e na elaboração dos exemplos simulados. A validação dos parâmetros e das decisões propostas faz parte da revisão da equipe.

## Referências

1. **Motiva e FIAP.** *Challenge 2026 — Centro Inteligente de Monitoramento de Ativos Rodoviários*. Enunciado da Sprint 1 fornecido para esta atividade.
2. **Motiva AutoBan.** *Carta de Serviços ao Usuário*. Revisão de janeiro de 2026, seções 3.5 a 3.7. [Documento oficial em PDF](https://rodovias.motiva.com.br/content/dam/conteudo-multicanal/rodovias/conteudo/pt/midia/autoban/carta-aos-usuarios/CARTA%20DE%20SERVI%C3%87OS%20AO%20USU%C3%81RIO%20-%20Atualizada_jan_2026.pdf)
3. **Agência Nacional de Transportes Terrestres.** *Programa de Exploração da Rodovia, concessão BR-381/MG/SP*, volume I. Sistemas SAT, CFTV, PMV e monitoramento meteorológico nas seções 3.4.2.2, 3.4.2.4 a 3.4.2.6 e 3.4.2.10. [Documento oficial em PDF](https://www.gov.br/antt/pt-br/assuntos/rodovias/concessionarias/lista-de-concessoes/motiva-minas-sp/documentos-de-gestao/contrato-e-anexos/anexos-do-contrato/per-atualizado-contrato-reestruturado.pdf)
4. **U.S. Department of Energy, Federal Energy Management Program.** *Operations and Maintenance Challenges and Solutions*. Estratégias corretiva, preventiva e preditiva. [Guia de operação e manutenção](https://www.energy.gov/cmei/femp/operations-and-maintenance-challenges-and-solutions)
5. **Python Software Foundation.** *Estruturas de dados*, capítulo 5 do tutorial de Python. Consulta por chave, iteração e ordenação. [Documentação em português](https://docs.python.org/pt-br/3/tutorial/datastructures.html)
6. **Scikit-learn developers.** *Cross-validation: evaluating estimator performance*, seção 3.1.2.6. Avaliação temporal em observações futuras. [Documentação de validação temporal](https://scikit-learn.org/stable/modules/cross_validation.html#cross-validation-of-time-series-data)
