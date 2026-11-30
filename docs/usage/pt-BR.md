# SmeggTuner: Guia de uso

SmeggTuner 1.4.9

[Guia de uso (smeggtuner.com)](https://smeggtuner.com/pt-BR/docs/)

1. [Primeiro uso](#primeiro-uso)
2. [A tela de sintonia](#a-tela-de-sintonia)
3. [Cada botão da barra de ferramentas](#cada-botão-da-barra-de-ferramentas)
4. [Configurações](#configurações)
5. [Gerador de sinal](#gerador-de-sinal)
6. [Gravações WAV](#gravações-wav)
7. [Calibração da placa de som](#calibração-da-placa-de-som)
8. [Teclado e pequenas janelas](#teclado-e-pequenas-janelas)
9. [Se nada aparecer](#se-nada-aparecer)

Passe o mouse sobre um botão e espere um momento para ver o que ele faz. Não é necessário clicar. Clique em uma imagem para ampliá-la. Um botão colorido é selecionado; um botão pálido não está disponível no modo atual.

Este guia e suas imagens estão disponíveis offline através do **Ajuda** ou Sobre → Como usar o SmeggTuner. Sobre → Política de privacidade explica como o aplicativo trata seus dados, mesmo sem conexão com a internet.

No Android, permita o acesso ao microfone quando solicitado. Você ainda pode analisar um arquivo WAV se recusar. A captura de áudio é interrompida quando você sai do aplicativo. Em um telefone, o sintonizador mostra um gráfico de cada vez: as guias acima alternam entre Entrada, Notas e Espectro. O volume de saída está em **Configurações**, e **Ajuda** e **Sobre** são salas próprias ao lado de **Afinar** e **Configurações**. As configurações somente da área de trabalho, como a bandeja do sistema, não se aplicam ao Android.

## Primeiro uso

1. [Baixe e instale](https://smeggtuner.com/pt-BR/#downloads) → abra **SmeggTuner** no menu de aplicativos.
2. Conecte seu microfone → abra o menu do microfone → escolha-o.
3. Para uma primeira tentativa, escolha um registro de palheta única no acordeão. Deixe **Auto**, **Nota isolada** e **Palhetas** 1 selecionados.
4. Clique no triângulo **Iniciar a medição pelo microfone** verde. Se solicitado: **Calibrar agora** → espere cerca de um minuto → **Voltar** → **Iniciar a medição pelo microfone** novamente.
5. Fique quieto durante os primeiros segundos → toque uma nota continuamente → leia o número em **Palheta 1**. Uma leitura negativa significa que a nota é bemol. Uma leitura positiva significa que a nota é nítida. Zero significa que a nota está afinada.
6. Clique no quadrado **Parar** quando terminar.

As palhetas Tremolo são deliberadamente compensadas. Nem todos precisam ler zero.

## A tela de sintonia

Este exemplo tem todas as três palhetas do acordeão selecionadas, portanto todos os cartões de resultados ficam visíveis.

[![Todas as cartas na tela de ajuste, marcadas de A a G](../../assets/screenshots/usage-pt-BR.png)](../../assets/screenshots/usage-pt-BR.png)

| Cartão | O que mostra ou faz |
|---|---|
| A - Entrada | O som chegando ao microfone. Seu cabeçalho mostra o nível de entrada durante a execução. **Sinal muito forte** significa que o som está sobrecarregando a entrada; afaste-se ou diminua o nível de entrada. |
| B - Notas | O intervalo de notas. Clique em uma nota para escolhê-la manualmente. Manter o mouse pressionado também reproduz essa nota, a menos que a saída seja silenciada; arrastar se move entre as notas. **Auto** retorna à detecção automática. No modo Acordes, clicar reproduz uma nota, mas não a fixa. |
| C - Espectro | As frequências do som. Os picos ajudam você a ver os juncos e seus tons. Este é um display, não um botão. |
| D - Nota e A4 | O nome da nota, frequência em Hz e status. **Estável** aparece quando o sintonizador tem uma leitura estável. Clique no número **A4**, digite o passo de referência e pressione **Enter**. A faixa é de 430 a 450 Hz; **Esc** cancela a edição. Deixe em 440, a menos que precise de outra referência. |
| E - Escala de desvio | Mostra a que distância o som está da afinação selecionada: a esquerda é mais baixa, a direita é mais alta, o centro é zero. |
| F - Palheta 1 / Palheta 2 / Palheta 3 | Cada carta mostra o desvio daquela palheta. Um resultado em branco ou **não detectada** não é zero. Oitavas e acordes mudam os sons que essas cartas representam. |
| F - Bata 1 a 2 | A velocidade da batida entre a primeira e a segunda palheta. |
| F - Bata 2 a 3 | A velocidade da batida entre a segunda e a terceira palhetas. |
| G - Barra inferior | Nome do aplicativo, versão, mensagens, **Ajuda** e **Sobre**. Uma mensagem de erro aqui explica uma ação que falhou. |

Em uma janela pequena, Input / Notes / Spectrum tornam-se guias. O botão de controles de ajuste abre os controles extras da barra de ferramentas. Os botões esquerdo/direito ao lado dos cartões de resultados mostram os outros resultados quando nem todos cabem.

## Cada botão da barra de ferramentas

[![Barra de ferramentas ampliada com todos os controles numerados de 1 a 22](../../assets/screenshots/usage-toolbar-pt-BR.png)](../../assets/screenshots/usage-toolbar-pt-BR.png)

| Não. | Botão ou controle | O que fazer |
|---|---|---|
| 1 | Iniciar a medição pelo microfone / Parar | Triângulo verde: ouça o microfone. Quadrado: pare de ouvir. Para um arquivo WAV, use seu próprio botão Play. |
| 2 | Menu microfone/arquivo | Escolha **Microfone padrão do sistema**, um microfone nomeado ou **Analisar gravação…** para abrir um arquivo WAV. **Atualizar a lista de dispositivos** procura um microfone recém-conectado. Pare primeiro para alterar a entrada. |
| 3 | Relógio / calibração | Abra a calibração da placa de som. Este lembrete aparece quando a calibração está faltando, não é confiável ou está em execução. Você também pode abrir a calibração em Configurações. |
| 4 | Auto | Deixe o aplicativo escolher a nota que você está tocando. |
| 5 | Seta para a esquerda | Com uma nota fixada, escolha a próxima nota inferior. |
| 6 | Nome da nota | Clique para fixar a nota atual. Clique novamente ou use **Auto** para liberá-lo. |
| 7 | Seta para a direita | Com uma nota fixada, escolha a próxima nota mais alta. |
| 8 | Nota isolada | Meça uma nota com até três palhetas soando juntas. |
| 9 | Oitavas | Meça uma nota junto com suas oitavas superiores. |
| 10 | Acordes | Meça um acorde de três notas. Observe que os botões de fixação e seleção de palheta estão desativados aqui. |
| 11 | Juncos 1 | Inclua a primeira palheta. Nas oitavas, esta é a nota base e permanece acesa. |
| 12 | Juncos 2 | Inclua a segunda palheta. Nas oitavas, inclua a nota uma oitava acima. |
| 13 | Juncos 3 | Inclua a terceira palheta. Nas oitavas, inclua a nota duas oitavas acima. Pelo menos uma palheta deve permanecer selecionada na nota única. |
| 14 | Palestrante | Ative ou desative o som do aplicativo: tons de referência e reprodução de WAV. Isso não silencia o microfone. |
| 15 | Controle deslizante de volume | Altere o volume do som reproduzido pelo aplicativo. Passe o mouse para ver a porcentagem. Ative o som primeiro se o controle deslizante estiver desativado. |
| 16 | Símbolo de onda | Abra ou feche o gerador de sinal descrito abaixo. |
| 17 | Floco de neve | Mantenha cada leitura estável até que a nota termine. Clique novamente para desligar isso. |
| 18 | Orelha | Aprenda novamente o ruído de fundo da sala. Fique quieto por cerca de quatro segundos. Disponível enquanto o microfone está funcionando e ainda não está aprendendo. |
| 19 | Afinar | Retorne à tela de sintonia. |
| 20 | Configurações | Abra as configurações descritas abaixo. |
| 21 | Ajuda | Mostre as instruções integradas e os atalhos de teclado. Feche com **X**. |
| 22 | Sobre | Mostre a versão, guia de uso offline, política de privacidade e licença. Use o link do e-mail para entrar em contato com o suporte técnico ou Ko-fi para fazer uma doação. Feche com **X**. |

## Configurações

As alterações são salvas automaticamente. Clique em **Afinar** para retornar.

[![Os quatro grupos de configurações ampliados: microfone, detecção, leituras e aparência](../../assets/screenshots/usage-settings-pt-BR.png)](../../assets/screenshots/usage-settings-pt-BR.png)

| Grupo | Controle | Significado |
|---|---|---|
| A - Microfone | Dispositivo de entrada + seta de atualização | Escolha o microfone; atualize a lista depois de conectar um. Pare de ajustar antes de alterá-lo. |
| A | Zumbido da rede: Nenhum / 50 Hz / 60 Hz | Deixe o **Nenhum**, a menos que você ouça um zumbido na rede elétrica. Escolha a frequência apropriada para filtrá-la. Pare de ajustar antes de alterar isso. |
| A | Calibração da placa de som: aberta | Mostrar a tela de calibração sem iniciar uma medição. |
| A | Calibrar / Cancelar | Inicie a calibração ou cancele uma que esteja em execução. O texto próximo mostra seu status. |
| A | Volume de entrada automático | Deixe o aplicativo ajustar o nível do microfone durante a medição, se o dispositivo suportar. |
| B - Detecção | Rápida / Equilibrada / Estável | **Rápida** segue as alterações rapidamente, mas pode escolher a nota errada. **Equilibrada** é uma configuração intermediária. **Estável** altera as notas mais lentamente. |
| B | Transpor: menos / mais | Defina quantos semitons o instrumento soa acima dos nomes das notas, de 0 a 11. Usado no modo Nota única. Deixe 0 para um instrumento não transposto. |
| B | Leitura contínua da nota selecionada | Mostrar atualizações antes que a nota escolhida manualmente seja bloqueada. |
| B | Bloquear a frequência do lá4 | Evite alterações no campo A4 na tela de ajuste. |
| C - Medições | Tolerâncias: Reed/Batida | Digite quanto desvio você aceita. Números menores significam um julgamento mais rigoroso. Essas configurações não alteram o som. |
| C | Unidade de desvio: unidades/centavos | Escolha como o desvio reed é exibido. Uma unidade equivale a 0,06% da frequência da nota; um centavo é um centésimo de semitom. |
| C | Unidade dos batimentos | Escolha **Hz** para ler a frequência de batimento em hertz. O outro botão mostra a unidade selecionada para desvio reed. |
| C | Nomes das notas | Escolha nomes internacionais B, alemão **H**, Do Re Mi ou polonês C Cis D... H. |
| D - Aparência | Tema: Sistema/Claro/Escuro | Siga o tema da área de trabalho ou escolha uma tela clara ou escura. |
| D | Acento: Desktop / Personalizado | Siga a cor da área de trabalho ou escolha a sua própria. Em **Personalizada**, clique no quadrado colorido para abrir o seletor. Escolha uma cor → **Aceitar**. **Cancelar** ou **X** descarta a escolha. |
| D | Seletor de cores | Clique em um quadrado predefinido, digite um código de cor em #rrggbb ou arraste **Matiz** (cor), **Saturação** (intensidade da cor) e **Valor** (brilho). O quadrado de visualização mostra sua escolha. **Aceitar** aplica isso; Cancelar / X descarta. |
| D | Idioma | Escolha o idioma de exibição na lista. |
| D | Minimizar para a área de notificação ao fechar | Fechar a janela deixa o aplicativo em execução ao lado do relógio da área de trabalho. Clique no ícone da bandeja para ocultá-lo/mostrá-lo; o menu da bandeja possui **Mostrar** e **Sair**. |

## Gerador de sinal

Clique no botão 16 da barra de ferramentas para abri-lo. Ele reproduz um som de referência para comparação de ouvido. Clique em 16 novamente para retornar às leituras.

[![Gerador de sinal com seus seis grupos de controles marcados](../../assets/screenshots/usage-signal-pt-BR.png)](../../assets/screenshots/usage-signal-pt-BR.png)

| Não. | Controle | O que isso faz |
|---|---|---|
| 1 | Setas esquerda/direita e nota | Escolha uma nota mais baixa ou mais alta. A nota e as frequências abaixo dela mostram o que será reproduzido. O cabeçalho mostra a referência A4. |
| 2 | Menos / número / mais | Defina o deslocamento de cada tom em centavos. Menos reduz em um centavo; mais aumenta. Você também pode digitar o número e pressionar Enter. Faixa: -100 a +100. **Esc** cancela a digitação. |
| 3 | X ao lado de um tom | Remova esse tom. O último tom não pode ser removido. |
| 4 | Adicionar um som | Adicione outro som, até quatro juntos. Cada um recebe seu próprio deslocamento. |
| 5 | Senoidal / Som de palheta | **Senoidal** reproduz um tom puro. **Som de palheta** adiciona tons para imitar uma palheta. |
| 6 | Reproduzir / Parar | Inicie ou pare o som de referência. Sem nenhuma nota escolhida, o Play aguarda pela primeira nota detectada. Enquanto o tom soa, a medição do microfone é pausada. |

O alto-falante superior e o controle deslizante de volume também controlam esse som. A placa **Entrada** permanece acima do gerador.

## Gravações WAV

Menu do microfone 2 → **Analisar gravação…** → selecione um arquivo WAV → **Abrir**. **Cancelar** deixa a entrada atual inalterada. O cartão de arquivo substitui **Entrada**.

[![Botões de reprodução WAV e forma de onda com controles numerados](../../assets/screenshots/usage-file-pt-BR.png)](../../assets/screenshots/usage-file-pt-BR.png)

| Não. | Controle | O que isso faz |
|---|---|---|
| 1 | Reproduzir / Pausa | Reproduza e meça a gravação; pausar na posição atual. |
| 2 | Parar | Pare e retorne ao início da parte selecionada. |
| 3 | Pular para começar | Salte para o início da parte selecionada. |
| 4 | Pular para o final | Salte até o fim. |
| 5 | Ciclo | Repita a parte selecionada ou o arquivo inteiro se nada estiver selecionado. |
| 6 | Lupa menos | Diminua o zoom para ver mais da gravação. |
| 7 | Lupa mais | Aumente o zoom para ver uma parte menor em detalhes. |
| 8 | Expandir setas | Mostre toda a gravação. |
| 9 | Limpar seleção | Selecione toda a gravação novamente. |
| A | Forma de onda e linha do tempo | Clique para mover a posição de jogo. Arraste pela forma de onda para selecionar uma parte. Arraste o indicador de reprodução ou a linha do tempo para percorrer o som. Zoom da roda do mouse; Shift + roda move a visualização lateralmente. |
| B | Faixa de visão geral inferior | Clique ou arraste para mover a janela visível pela gravação. |
| - | Nome do arquivo e contador de tempo | O cabeçalho mostra o nome do arquivo, posição atual e duração total. |

Use o alto-falante superior e o controle deslizante de volume para reproduzir o som. Em uma pequena janela, os controles extras do arquivo estão sob o botão de controles de ajuste. Para retornar à sintonia ao vivo: pare a reprodução → menu do microfone → escolha seu microfone → **Iniciar a medição pelo microfone**.

## Calibração da placa de som

Abra o botão do relógio 3 ou Configurações → Calibração da placa de som → Abrir. Corrige o tempo da placa de som separadamente para cada microfone. Nenhuma nota precisa ser tocada.

[![Estágios de calibração, status, medições e botões de ação](../../assets/screenshots/usage-calibration-pt-BR.png)](../../assets/screenshots/usage-calibration-pt-BR.png)

| Não. | Área ou controle | O que isso significa |
|---|---|---|
| 1 | Aquecimento → Medir → Concluído | O estágio atual. Um indicador de progresso aparece durante a medição. |
| 2 | Status e resultado | Diz se a calibração está faltando, em execução, bem-sucedida ou não confiável. Siga a mensagem se ela solicitar que você tente novamente. |
| 3 | Figuras e gráfico do relógio | Deslocamento do relógio: erro de tempo medido. Estabilidade: quanto varia. Taxa de amostragem: amostras de áudio por segundo. Decorrido: tempo gasto. Desistências: blocos de áudio ausentes. Estas são leituras, não configurações. |
| 4 | Voltar / Cancelar | Retorne à tela anterior; durante a medição, este botão cancela a calibração. |
| 5 | Calibrar / Calibrar novamente | Inicie uma medição ou repita-a. Espere até terminar, geralmente cerca de um minuto. |

No primeiro início, **Calibrar agora** abre e inicia este processo. **Continuar sem correção** inicia o ajuste sem essa correção. Após a calibração, retorne ao Tune e pressione Iniciar.

## Teclado e pequenas janelas

| Onde | Chaves | Ação |
|---|---|---|
| Telas principais | 1 / 2 | Sintonia / Configurações. Estas teclas não selecionam contagens reed. |
| Sintonizador | A | Alternar seleção de nota automática/manual. |
| Nota fixada | Esquerda/Direita ou vírgula/ponto final | Nota anterior/próxima. |
| Sintonizador | **H**; **Space** com entrada de microfone | Alternar espera. |
| Gerador de sinal | **Space**; Esquerda/Direita; Para baixo / para cima | Reproduzir/parar; mude um semitom; mudar uma oitava. |
| Arquivo WAV | **Space**, **Home**/**End**, **L**, **M** | Reproduzir/pausar, início/fim selecionado, loop, mudo. |
| Arquivo WAV | +/-, **F**, **S** | Amplie/diminua o zoom, ajuste o arquivo inteiro, ajuste a parte selecionada. |

Os atalhos não assumem o controle enquanto você digita em um campo ou usa uma caixa de diálogo aberta. Em uma pequena janela, use as guias Entrada/Notas/Espectro, o menu de controles extras da barra de ferramentas e as setas ao lado dos cartões de resultados.

## Se nada aparecer

Pare → verifique o microfone → Iniciar. Fique quieto enquanto o aplicativo aprende o ruído da sala e, em seguida, segure uma nota com firmeza. **Muito baixo** significa que não consegue ouvir som suficiente. **Sinal pouco confiável** significa que a entrada não é confiável. Um controle cinza geralmente fica disponível após parar, alterar o modo ou selecionar uma nota; passe o mouse sobre ele para saber o motivo.

Se uma janela de relatório de erros for aberta, a mensagem e os detalhes descrevem a falha. Seus botões disponíveis são:

| Botão | Ação |
|---|---|
| Copiar relatório / Salvar relatório | Copie o relatório ou salve-o em um arquivo. |
| Relatório por e-mail/Mostrar arquivo de log | Abra seu aplicativo de e-mail com o relatório ou abra o arquivo de log. |
| Aguarde/feche e informe | Dê mais tempo a um aplicativo que não responde ou feche-o e prepare seu relatório. |
| Fechar / Reiniciar | Ignore a janela do relatório ou tente iniciar o aplicativo novamente. |
