[English](RELEASE_NOTES_v0.1.3.md) | Português (Brasil)

# DeckTech v0.1.3

O DeckTech v0.1.3 conclui a ativação do PRO sozinho depois que você cola a licença e prepara a conexão com a Alexa, que aguarda a certificação da Amazon. Os recursos grátis do DeckTech seguem grátis, sem precisar criar conta.

Atualizando da v0.1.2: instale a versão nova em cada computador e aparelho que você usa. O contrato de licença não mudou. Se você atualiza da v0.1.1 ou de uma versão anterior, aceite o contrato de novo no computador e no app Android. No Android, o computador pareado avisa quando há um APK novo; toque em Atualizar no app para baixar e instalar. No navegador do celular, as páginas atualizadas vêm do computador.

NDI® é uma marca registrada da Vizrt NDI AB. [ndi.video](https://ndi.video/)

## Mudanças

- Alexa (PRO): esta versão traz o endereço do serviço online do DeckTech, e o cartão da Alexa na página PRO mostra Em análise pela Amazon. A skill aguarda a certificação da Amazon, por isso ainda não dá para conectar a sua conta da Alexa. O DeckTech só fala com o serviço depois que a Alexa é ligada nesse cartão. Não há data prometida.
- Alexa (PRO): o exemplo do cartão agora é um comando que vale para este tipo de skill, “Alexa, ligue gravação”.

## Correções

- PRO: depois de colar a licença, o DeckTech agora conclui a ativação sozinho. Antes, um computador podia ficar em pausa até você tocar em Verificar agora. A página do PRO só diz que o PRO está ligado quando ele está.
- Painel no navegador do computador: clicar numa tecla com o mouse agora funciona. Antes, só o toque e o teclado abriam as teclas.
- Ar-condicionado (PRO): os botões − e + agora ficam um de cada lado da temperatura, e o modo em uso aparece em destaque.
- Janela do DeckTech no Windows: as teclas de sites agora mostram o ícone do site, como no celular, no lugar de uma letra. Os endereços da sua própria rede continuam com a letra.
- vMix (PRO): as teclas do vMix agora mostram o ícone do vMix no lugar de um símbolo genérico.

## Problemas conhecidos

- O Philips Hue ainda não foi testado com uma ponte real.
- Os Atalhos da Apple ainda não foram testados em um Mac ou iPhone de verdade.
- O Home Assistant e o MQTT ainda não foram testados no Home Assistant OS nem no Mosquitto.
- As ações que outros aparelhos disparam ainda não foram testadas em aparelhos de verdade.
- A câmera do celular envia vídeo somente em um computador Windows. No Mac ainda não funciona. Nem o navegador nem o iPhone enviam a câmera. O painel continua funcionando.
- A janela do DeckTech no computador não mostra a imagem ao vivo da câmera do celular; use o OBS ou outro programa NDI® na sua rede para ver o vídeo.
- Cartões PRO de mesa de produção não foram validados em todas as combinações de SO suportadas.
- Alexa: aguarda a certificação da Amazon. A conexão ainda não está aberta aos clientes. Não há data prometida.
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
