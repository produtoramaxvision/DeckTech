[English](RELEASE_NOTES_v0.1.2.md) | Português (Brasil)

# DeckTech v0.1.2

O DeckTech v0.1.2 deixa você usar a câmera do celular no OBS, controlar o vMix e o ar-condicionado, e usar o produto em espanhol. A compra continua aberta pelo checkout da Stripe, com cartão ou Pix, e os recursos grátis do DeckTech seguem grátis, sem precisar criar conta.

Atualizando da v0.1.1: instale a versão nova em cada computador e aparelho que você usa. Aceite de novo o contrato de licença no computador e no app Android: a cláusula 7.2 agora diz que o Windows instala a atualização quando você sai do DeckTech pelo menu da bandeja. Até o aceite no computador, o servidor não inicia e o celular não se conecta. No Android, o computador pareado avisa quando há um APK novo; toque em Atualizar no app para baixar e instalar. No navegador do celular, as páginas atualizadas vêm do computador.

NDI® é uma marca registrada da Vizrt NDI AB. [ndi.video](https://ndi.video/)

## Novidades

- Câmera do celular para NDI® (PRO): em um computador com Windows e o PRO ativado, um celular pareado que ocupa um lugar PRO pode enviar vídeo ao vivo (sem áudio) depois que você autoriza o pedido na janela do DeckTech. Use o app DeckTech para Android; nem o navegador nem o iPhone enviam a câmera. A câmera do celular ainda não está disponível no Mac.
- Ajustes da câmera no celular: você escolhe a câmera, o tamanho e os quadros por segundo quando existirem, e ajusta zoom, foco e luz quando o aparelho permitir. Os valores escolhidos são lembrados por lente, a lanterna sempre começa desligada e, se a câmera escolhida não abrir, o DeckTech volta para a câmera anterior que funcionava. O restante está no [manual](https://decktech.com.br/manual#integracoes-celular-camera).
- OBS e a câmera do celular: instale o NDI® Runtime gratuito e o complemento DistroAV gratuito no computador com Windows para o OBS usar a fonte. Outros programas NDI® na mesma rede também podem usar a fonte.
- vMix (PRO): conecte ao vMix neste computador ou na rede local pelo cartão do PRO, com o endereço e a porta (o padrão é 8099). Você vê a lista de entradas e pode fixar entradas nas teclas do painel, para um toque no celular enviar essa entrada ao preview do vMix. Isso pede o DeckTech PRO e o vMix alcançável nessa rede.
- Ar-condicionado pelo Home Assistant: toque na tecla do ar-condicionado para escolher a temperatura desejada e o modo, como Frio ou Calor. Toques seguidos viram um pedido só. Isso pede o Home Assistant conectado no computador.
- Espanhol (Español): dá para usar o site, o manual, as páginas de ajuda, o painel do celular, a janela do Windows, a janela do Mac, o app Android, as páginas do PRO, os e-mails do comprador e as páginas da licença em espanhol. No Windows a janela segue o idioma de exibição quando ele for português, inglês ou espanhol. No Mac o seletor de idioma agora lista Português, English e Español. A caixa de seleção do checkout e as páginas da licença abertas em espanhol também mostram texto em espanhol.
- Comprar de novo depois de uma desistência: em até 7 dias depois de receber a licença você pode desistir em https://decktech.com.br/arrependimento. Uma desistência anterior não impede uma compra posterior com o mesmo e-mail. O tratamento de fraude confirmada por disputas e alertas antecipados de fraude permanece o mesmo.
- Mensagens mais claras: quando a conexão ou uma ação falha, o celular pode mostrar uma frase no seu idioma, no lugar de um código curto.
- Blog: posts em espanhol junto ao português e ao inglês onde o blog já existia.

## Segurança e privacidade

O computador responde a pedidos enviados ao endereço dele e recusa mudanças que outro site tente fazer pelo seu navegador. O código de acesso continua protegendo o painel. A câmera só começa depois que alguém autoriza no computador.

## Correções

- Celular: os avisos de atualização e os textos de atualização agora aparecem em espanhol.
- Celular: a tela de entrada e o aviso de atualização eram difíceis de ler, porque um fundo fosco ficava por cima. Agora eles ficam sobre um fundo sólido.
- Celular: o texto do cartão do OBS, das marcas dos itens recentes, do campo de entrada e do aviso de atualização saía cortado ou fraco demais. Agora ele aparece inteiro.
- Celular: quando a conexão ou uma ação falha, o celular agora mostra todas as mensagens que o computador pode enviar.
- Celular: o pareamento do Philips Hue ou do Home Assistant não é mais desfeito por uma leitura atrasada, e o cartão espera enquanto você edita as credenciais.
- Celular: se você fechava os controles do ar-condicionado, uma mudança de modo já escolhida podia se perder. Agora ela permanece.
- Celular: o DeckTech podia gravar um código de acesso do Home Assistant que não funcionava. Agora ele confere o código antes de trocar o que estava salvo.
- Windows: o contorno de foco do teclado voltou a aparecer.
- Windows: o fundo da janela da câmera e os botões da marca eram difíceis de ver no tema claro. Agora o contraste está mais forte.
- Windows: depois que você trocava o tema claro ou escuro, alguns botões ficavam com as cores antigas. Agora eles acompanham o tema novo.
- Windows: a janela, a bandeja e o texto de inicialização aparecem em espanhol quando o idioma de exibição é espanhol.
- Mac: a janela aparece em espanhol, e as páginas do PRO abertas no navegador mantêm o espanhol.
- Mac: depois de uma atualização, o app da barra de menus abre e aceita de novo o próprio servidor local.
- Android: o app mostra espanhol nas páginas que carrega do computador.
- Site: a FAQ ficou mais fácil de ler em tela larga e no leitor estático.
- Site: o atalho do tutorial para o manual em espanhol agora está escrito em espanhol.

## Problemas conhecidos

- O Philips Hue ainda não foi testado com uma ponte real.
- Os Atalhos da Apple ainda não foram testados em um Mac ou iPhone de verdade.
- O Home Assistant e o MQTT ainda não foram testados no Home Assistant OS nem no Mosquitto.
- As ações que outros aparelhos disparam ainda não foram testadas em aparelhos de verdade.
- A câmera do celular envia vídeo somente em um computador Windows. No Mac ainda não funciona. Nem o navegador nem o iPhone enviam a câmera. O painel continua funcionando.
- A janela do DeckTech no computador não mostra a imagem ao vivo da câmera do celular; use o OBS ou outro programa NDI® na sua rede para ver o vídeo.
- Cartões PRO de mesa de produção não foram validados em todas as combinações de SO suportadas.
- Alexa: não está disponível nesta versão. A conexão precisa do serviço online da MaxVision, da certificação da skill pela Amazon e de uma atualização futura do DeckTech. Não há data prometida.
- Um pedido do PowerShell que trava no Windows ainda pode levar cerca de 60 segundos para falhar.

## Requisitos

- Windows 10 ou 11 (64 bits, x64, 10240 ou superior).
- macOS 14 ou posterior.
- Android 5.0 ou posterior para o APK. iPhone e outros clientes no navegador usam o painel web.
- O computador e o celular precisam estar na mesma rede local. Ativação e verificações do PRO precisam de internet no computador ou em outro aparelho usado na troca offline.

## Instalação e checksums

Baixe o arquivo da sua plataforma nos assets desta release e confira `SHA256SUMS.txt` antes de instalar. O DMG também traz `DeckTech-macOS.dmg.sha256`.

O instalador do Windows não é assinado com certificado de código, então o SmartScreen pode avisar na primeira execução. O instalador e as propriedades do app identificam a Produtora MaxVision como editora. O app no macOS é assinado ad-hoc e não é notarizado. A janela do Windows segue o idioma de exibição do Windows (português, inglês ou espanhol); o painel do celular suporta português, inglês e espanhol. Conexões no iPhone e no navegador usam HTTP sem criptografia: use uma rede local confiável. O app Android usa HTTPS com o certificado da instalação pareada fixado.

O [README](https://github.com/produtoramaxvision/DeckTech/blob/main/README.pt-BR.md) explica a primeira abertura. Para resolver problemas, consulte [SUPPORT](https://github.com/produtoramaxvision/DeckTech/blob/main/SUPPORT.pt-BR.md) e o [tutorial rápido](https://decktech.com.br/tutorial-decktech) em português, inglês e espanhol.
