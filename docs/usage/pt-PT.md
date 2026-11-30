# SmeggTuner: Guia de utilização

SmeggTuner 1.4.9

[Guia de utilização (smeggtuner.com)](https://smeggtuner.com/pt-PT/docs/)

1. [Primeiro uso](#primeiro-uso)
2. [A tela de sintonia](#a-tela-de-sintonia)
3. [Cada botão da barra de ferramentas](#cada-botão-da-barra-de-ferramentas)
4. [Definições](#definições)
5. [Gerador de sinal](#gerador-de-sinal)
6. [Gravações WAV](#gravações-wav)
7. [Calibração da placa de som](#calibração-da-placa-de-som)
8. [Teclado e pequenas janelas](#teclado-e-pequenas-janelas)
9. [Se nada aparecer](#se-nada-aparecer)

Passe o rato sobre um botão e aguarde um momento para ver o que faz. Não é necessário clicar. Clique numa imagem para ampliá-la. Um botão colorido é selecionado; um botão pálido não está disponível no modo atual.

Este guia e as suas imagens estão disponíveis offline através da **Ajuda** ou Sobre → Como utilizar o SmeggTuner. Sobre → Política de privacidade explica como a aplicação trata os seus dados, mesmo sem ligação à internet.

No Android, permita o acesso ao microfone quando solicitado. Pode ainda analisar um ficheiro WAV se recusar. A captura de áudio é interrompida quando sai da aplicação. Num telefone, o sintonizador mostra um gráfico de cada vez: os separadores acima alternam entre Entrada, Notas e Espectro. O volume de saída está em **Definições**, e **Ajuda** e **Acerca de** são salas próprias ao lado de **Afinar** e **Definições**. As definições apenas da área de trabalho, como a bandeja do sistema, não se aplicam ao Android.

## Primeiro uso

1. [Descarregue e instale](https://smeggtuner.com/pt-PT/#downloads) → abra o **SmeggTuner** no menu de aplicações.
2. Ligue o seu microfone → abra o menu do microfone → escolha-o.
3. Para uma primeira tentativa, escolha um registo de palheta única no acordeão. Deixe **Auto**, **Nota isolada** e **Palhetas** 1 selecionados.
4. Clique no triângulo **Iniciar a medição com o microfone** verde. Se solicitado: **Calibrar agora** → aguarde cerca de um minuto → **Voltar** → **Iniciar a medição com o microfone** novamente.
5. Mantenha-se quieto durante os primeiros segundos → toque uma nota continuamente → leia o número em **Palheta 1**. Uma leitura negativa significa que a nota é bemol. Uma leitura positiva significa que a nota é nítida. Zero significa que a nota está afinada.
6. Clique no quadrado **Parar** quando terminar.

As palhetas Tremolo são deliberadamente compensadas. Nem todos têm de ler zero.

## A tela de sintonia

Este exemplo tem as três palhetas do acordeão selecionadas, pelo que todos os cartões de resultados são visíveis.

[![Todas as cartas no ecrã de ajuste, marcadas de A a G](../../assets/screenshots/usage-pt-PT.png)](../../assets/screenshots/usage-pt-PT.png)

| Cartão | O que mostra ou faz |
|---|---|
| A - Entrada | O som a chegar ao microfone. O seu cabeçalho mostra o nível de entrada durante a execução. **Sinal demasiado forte** significa que o som está a sobrecarregar a entrada; afaste-se ou diminua o nível de entrada. |
| B - Notas | O intervalo de notas. Clique numa nota para escolhê-la manualmente. Manter o rato pressionado também reproduz esta nota, a menos que a saída seja silenciada; arrastar se move entre notas. **Auto** regressa à deteção automática. No modo Acordes, clicar reproduz uma nota, mas não a fixa. |
| C - Espetro | As frequências do som. Os picos ajudam-no a ver os juncos e os seus tons. Este é um visor, não um botão. |
| D - Nota e A4 | O nome da nota, a frequência em Hz e o estado. **Estável** aparece quando o sintonizador tem uma leitura estável. Clique no número **A4**, introduza o passo de referência e prima **Enter**. A gama é de 430 a 450 Hz; **Esc** cancela a edição. Deixe em 440, a não ser que precise de outra referência. |
| E - Escala de desvio | Mostra a que distância está o som da afinação selecionada: a esquerda é mais baixa, a direita é mais alta, o centro é zero. |
| F - Palheta 1 / Palheta 2 / Palheta 3 | Cada carta mostra o desvio dessa palheta. Um resultado em branco ou **não detetada** não é zero. Oitavas e acordes mudam os sons que estas cartas representam. |
| F - Bata 1 a 2 | A velocidade da batida entre a primeira e a segunda palheta. |
| F - Bata 2 a 3 | A velocidade da batida entre a segunda e a terceira palhetas. |
| G - Barra inferior | Nome da aplicação, versão, mensagens, **Ajuda** e **Acerca de**. Uma mensagem de erro aqui explica uma ação que falhou. |

Numa janela pequena, Input/Notes/Spectrum tornam-se separadores. O botão de controlos de ajuste abre os controlos extra da barra de ferramentas. Os botões esquerdo/direito junto aos cartões de resultados mostram os outros resultados quando nem todos cabem.

## Cada botão da barra de ferramentas

[![Barra de ferramentas ampliada com todos os controlos numerados de 1 a 22](../../assets/screenshots/usage-toolbar-pt-PT.png)](../../assets/screenshots/usage-toolbar-pt-PT.png)

| Não. | Botão ou comando | O que fazer |
|---|---|---|
| 1 | Iniciar a medição com o microfone / Parar | Triângulo verde: ouça o microfone. Quadrado: pare de ouvir. Para um ficheiro WAV, utilize o seu próprio botão Play. |
| 2 | Menu microfone/ficheiro | Escolha **Microfone predefinido do sistema**, um microfone nomeado ou **Analisar gravação…** para abrir um ficheiro WAV. **Atualizar a lista de dispositivos** procura um microfone recém-ligado. Pare primeiro para alterar a entrada. |
| 3 | Relógio / calibração | Abra a calibração da placa de som. Este lembrete aparece quando a calibração está em falta, não é fiável ou está a ser executada. Também pode abrir a calibração em Definições. |
| 4 | Auto | Deixe a aplicação escolher a nota que está a tocar. |
| 5 | Seta para a esquerda | Com uma nota fixa, escolha a nota inferior seguinte. |
| 6 | Nome da nota | Clique para fixar a nota atual. Clique novamente ou use o **Auto** para o libertar. |
| 7 | Seta para a direita | Com uma nota fixa, escolha a nota mais aguda seguinte. |
| 8 | Nota isolada | Meça uma nota com até três palhetas a soarem juntas. |
| 9 | Oitavas | Meça uma nota juntamente com as suas oitavas superiores. |
| 10 | Acordes | Meça um acorde de três notas. Note que os botões de fixação e seleção de palhetas estão aqui desativados. |
| 11 | Juncos 1 | Inclua a primeira palheta. Nas oitavas, esta é a nota base e mantém-se acesa. |
| 12 | Juncos 2 | Inclua a segunda palheta. Nas oitavas, inclua a nota uma oitava acima. |
| 13 | Juncos 3 | Inclua a terceira palheta. Nas oitavas, inclua a nota duas oitavas acima. Pelo menos uma palheta deve permanecer selecionada na nota simples. |
| 14 | Palestrante | Ative ou desative o som da aplicação: tons de referência e reprodução WAV. Isto não silencia o microfone. |
| 15 | Slider de volume | Altere o volume do som reproduzido pela aplicação. Passe o rato para ver a percentagem. Ative o som primeiro se o controlo deslizante estiver desativado. |
| 16 | Símbolo de onda | Abra ou feche o gerador de sinal descrito abaixo. |
| 17 | Floco de neve | Mantenha cada leitura estável até que a nota termine. Clique novamente para desligar isto. |
| 18 | Orelha | Aprenda novamente o ruído de fundo da sala. Fique quieto durante cerca de quatro segundos. Disponível enquanto o microfone está a funcionar e ainda não está a aprender. |
| 19 | Afinar | Volte ao ecrã de sintonia. |
| 20 | Definições | Abra as definições descritas abaixo. |
| 21 | Ajuda | Mostrar as instruções integradas e os atalhos de teclado. Feche com **X**. |
| 22 | Acerca de | Mostrar a versão, o guia de utilização offline, a política de privacidade e a licença. Utilize o link do e-mail para contactar o suporte técnico ou a Ko-fi para fazer um donativo. Feche com **X**. |

## Definições

As alterações são guardadas automaticamente. Clique em **Afinar** para voltar.

[![Os quatro grupos de definições alargados: microfone, deteção, leituras e aparência](../../assets/screenshots/usage-settings-pt-PT.png)](../../assets/screenshots/usage-settings-pt-PT.png)

| Grupo | Controle | Significado |
|---|---|---|
| A - Microfone | Dispositivo de entrada + seta de atualização | Escolha o microfone; atualize a lista depois de ligar um. Pare de ajustar antes de o alterar. |
| A | Zumbido da rede: Nenhum / 50 Hz / 60 Hz | Deixe o **Nenhum**, a menos que ouça um zumbido na rede elétrica. Escolha a frequência adequada para a filtrar. Pare de ajustar antes de alterar isso. |
| A | Calibração da placa de som: aberta | Mostrar o ecrã de calibração sem iniciar uma medição. |
| A | Calibrar / Cancelar | Inicie a calibração ou cancele uma que esteja a ser executada. O texto próximo mostra o seu estado. |
| A | Volume de entrada automático | Deixe a aplicação ajustar o nível do microfone durante a medição, se o dispositivo o suportar. |
| B - Deteção | Rápida / Equilibrada / Estável | O **Rápida** segue as alterações rapidamente, mas pode escolher a nota errada. **Equilibrada** é uma configuração intermédia. **Estável** altera as notas mais lentamente. |
| B | Transpor: menos / mais | Defina quantos semitons soa o instrumento acima dos nomes das notas, de 0 a 11. Utilizado no modo Nota simples. Seja 0 para um instrumento não transposto. |
| B | Leitura contínua da nota selecionada | Mostrar atualizações antes de a nota escolhida manualmente ser bloqueada. |
| B | Bloquear a frequência do lá4 | Evite alterações no campo A4 no ecrã de ajuste. |
| C - Medições | Tolerâncias: Reed/Batida | Introduza quanto desvio aceita. Números mais baixos significam um julgamento mais rigoroso. Estas definições não alteram o som. |
| C | Unidade de desvio: unidades/cêntimos | Escolha como o desvio reed é apresentado. Uma unidade equivale a 0,06% da frequência da nota; um cêntimo é um centésimo de semitom. |
| C | Unidade dos batimentos | Escolha **Hz** para ler a frequência de batimento em hertz. O outro botão mostra a unidade selecionada para o desvio reed. |
| C | Nomes das notas | Escolha os nomes internacionais B, alemão **H**, Do Re Mi ou polaco C Cis D... H. |
| D - Aparência | Tema: Sistema/Claro/Escuro | Siga o tema do ambiente de trabalho ou escolha um ecrã claro ou escuro. |
| D | Acento: Ambiente de Trabalho / Personalizado | Siga a cor do ambiente de trabalho ou escolha a sua própria. Em **Personalizada**, clique no quadrado colorido para abrir o seletor. Escolha uma cor → **Aceitar**. **Cancelar** ou **X** descarta a escolha. |
| D | Seletor de cores | Clique num quadrado predefinido, introduza um código de cor em #rrggbb ou arraste **Matiz** (cor), **Saturação** (intensidade da cor) e **Valor** (brilho). O quadrado de visualização mostra a sua escolha. A **Aceitar** aplica isso; Cancelar / X descarta. |
| D | Idioma | Escolha o idioma de apresentação na lista. |
| D | Minimizar para a área de notificação ao fechar | Fechar a janela deixa a aplicação em execução ao lado do relógio do ambiente de trabalho. Clique no ícone da bandeja para o ocultar/mostrar; o menu da bandeja tem **Mostrar** e **Sair**. |

## Gerador de sinal

Clique no botão 16 da barra de ferramentas para o abrir. Reproduz um som de referência para comparação de ouvidos. Clique novamente em 16 para voltar às leituras.

[![Gerador de sinal com os seus seis grupos de controlos marcados](../../assets/screenshots/usage-signal-pt-PT.png)](../../assets/screenshots/usage-signal-pt-PT.png)

| Não. | Controle | O que faz |
|---|---|---|
| 1 | Setas esquerda/direita e nota | Escolha uma nota mais grave ou mais aguda. A nota e as frequências abaixo dela mostram o que será reproduzido. O cabeçalho mostra a referência A4. |
| 2 | Menos/número/mais | Defina o deslocamento de cada tom em cêntimos. Menos reduz em um cêntimo; mais aumenta. Também pode digitar o número e premir Enter. Intervalo: -100 a +100. **Esc** cancela a digitação. |
| 3 | X ao lado de um tom | Remova esse tom. O último tom não pode ser removido. |
| 4 | Adicionar um som | Adicione outro som, até quatro juntos. Cada um recebe o seu próprio deslocamento. |
| 5 | Sinusoidal / Som de palheta | **Sinusoidal** reproduz um tom puro. **Som de palheta** adiciona tons para imitar uma palheta. |
| 6 | Reproduzir / Parar | Inicie ou pare o som de referência. Sem qualquer nota escolhida, o Play aguarda pela primeira nota detectada. Enquanto o tom soa, a medição do microfone é colocada em pausa. |

O altifalante superior e o deslizador de volume também controlam este som. A placa **Entrada** permanece acima do gerador.

## Gravações WAV

Menu do microfone 2 → **Analisar gravação…** → selecione um ficheiro WAV → **Abrir**. **Cancelar** deixa a entrada atual inalterada. O cartão de arquivo substitui o **Entrada**.

[![Botões de reprodução WAV e forma de onda com controlos numerados](../../assets/screenshots/usage-file-pt-PT.png)](../../assets/screenshots/usage-file-pt-PT.png)

| Não. | Controle | O que faz |
|---|---|---|
| 1 | Reproduzir / Pausa | Reproduza e meça a gravação; pausar na posição atual. |
| 2 | Parar | Pare e volte ao início da parte selecionada. |
| 3 | Saltar para começar | Salte para o início da parte selecionada. |
| 4 | Saltar para o final | Salte até ao fim. |
| 5 | Ciclo | Repita a parte selecionada ou o ficheiro inteiro se nada estiver selecionado. |
| 6 | Lupa menos | Diminua o zoom para ver mais da gravação. |
| 7 | Lupa mais | Aumente o zoom para ver uma parte mais pequena em detalhe. |
| 8 | Expandir setas | Mostre toda a gravação. |
| 9 | Limpar seleção | Selecione toda a gravação novamente. |
| A | Forma de onda e linha do tempo | Clique para mover a posição de jogo. Arraste pela forma de onda para selecionar uma peça. Arraste o indicador de reprodução ou a linha de tempo para percorrer o som. Zoom da roda do rato; Shift + roda move a visualização lateralmente. |
| B | Faixa de visão geral inferior | Clique ou arraste para mover a janela visível pela gravação. |
| - | Nome do ficheiro e contador de tempo | O cabeçalho mostra o nome do ficheiro, a posição atual e a duração total. |

Utilize o altifalante superior e o controlo deslizante de volume para reproduzir o som. Numa pequena janela, os controlos extra do ficheiro estão sob o botão de controlos de ajuste. Para voltar à sintonia em direto: pare a reprodução → menu do microfone → escolha o seu microfone → **Iniciar a medição com o microfone**.

## Calibração da placa de som

Abra o botão do relógio 3 ou Definições → Calibração da placa de som → Abrir. Corrige o tempo da placa de som separadamente para cada microfone. Nenhuma nota precisa de ser tocada.

[![Estágios de calibração, estado, medições e botões de ação](../../assets/screenshots/usage-calibration-pt-PT.png)](../../assets/screenshots/usage-calibration-pt-PT.png)

| Não. | Área ou controlo | O que significa |
|---|---|---|
| 1 | Aquecimento → Medir → Concluído | O estágio atual. Um indicador de progresso aparece durante a medição. |
| 2 | Estado e resultado | Diz se a calibração está em falta, em execução, bem-sucedida ou não fiável. Siga a mensagem se esta solicitar que tente novamente. |
| 3 | Figuras e gráfico do relógio | Deslocamento do relógio: erro de tempo medido. Estabilidade: quanto varia. Taxa de amostragem: amostras de áudio por segundo. Decorrido: tempo gasto. Desistências: blocos de áudio em falta. Estas são leituras, não definições. |
| 4 | Voltar / Cancelar | Volte ao ecrã anterior; durante a medição, este botão cancela a calibração. |
| 5 | Calibrar / Calibrar novamente | Inicie uma medição ou repita-a. Espere até terminar, geralmente cerca de um minuto. |

No primeiro arranque, o **Calibrar agora** abre e inicia este processo. O **Continuar sem correção** inicia o ajuste sem esta correção. Após a calibração, volte ao Tune e prima Iniciar.

## Teclado e pequenas janelas

| Onde | Chaves | Ação |
|---|---|---|
| Telas principais | 1 / 2 | Sintonia / Configurações. Estas teclas não seleccionam contagens de reed. |
| Sintonizador | A | Alternar seleção de nota automática/manual. |
| Nota fixada | Esquerda/Direita ou vírgula/ponto final | Nota anterior/seguinte. |
| Sintonizador | **H**; **Space** com entrada de microfone | Alternar espera. |
| Gerador de sinal | **Space**; Esquerda/Direita; Para baixo / para cima | Reproduzir/parar; mude um semitom; mudar uma oitava. |
| Arquivo WAV | **Space**, **Home**/**End**, **L**, **M** | Reproduzir/pausar, início/fim selecionado, loop, silêncio. |
| Arquivo WAV | +/-, **F**, **S** | Amplie/diminua o zoom, ajuste todo o ficheiro, ajuste a parte selecionada. |

Os atalhos não assumem o controlo enquanto escreve num campo ou utiliza uma caixa de diálogo aberta. Numa pequena janela, utilize os separadores Entrada/Notas/Espectro, o menu de controlos extra da barra de ferramentas e as setas junto aos cartões de resultados.

## Se nada aparecer

Pare → verifique o microfone → Iniciar. Fique quieto enquanto a aplicação aprende o ruído da sala e, em seguida, mantenha uma nota com firmeza. **Demasiado baixo** significa que não consegue ouvir som suficiente. **Sinal pouco fiável** significa que a entrada não é fiável. Um controlo cinzento fica geralmente disponível após parar, alterar o modo ou selecionar uma nota; passe o rato sobre ele para saber o motivo.

Se for aberta uma janela de relatório de erros, a mensagem e os detalhes descrevem a falha. Os seus botões disponíveis são:

| Botão | Ação |
|---|---|
| Copiar relatório / Guardar relatório | Copie o relatório ou guarde-o num ficheiro. |
| Relatório por e-mail/Mostrar ficheiro de registo | Abra a sua aplicação de e-mail com o relatório ou abra o ficheiro de registo. |
| Aguarde/feche e informe | Dê mais tempo a uma aplicação que não responde ou feche-a e prepare o seu relatório. |
| Fechar / Reiniciar | Ignore a janela do relatório ou tente iniciar a aplicação novamente. |
