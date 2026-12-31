[English](PRIVACY.md) | Português (Brasil)

# Aviso de Privacidade

Versão 1.2. Vigente a partir de 8 de janeiro de 2027, às 0h00 (horário de Brasília). Substitui a versão 1.1, de 30 de dezembro de 2026.

Versão em espanhol: [Español](https://decktech.com.br/privacidad).

**O que mudou em relação ao aviso de 27 de setembro de 2026:**

- o aviso passa a cobrir o DeckTech PRO: compra, entrega da licença, ativação e verificações da licença, vagas de aparelhos, o complemento para a Alexa e as integrações locais;
- novas tabelas mostram o que a versão gratuita envia e o que o PRO envia, com destinatário, motivo, prazo e base legal;
- a verificação de atualizações passa a ser feita ao iniciar com internet, e no Windows a atualização é baixada e instalada pelo aplicativo;
- entram os registros de acesso que o Marco Civil da Internet exige e os prazos de guarda do registro da venda e da desistência;
- entram a lista de fornecedores (Stripe, Resend, Cloudflare, Amazon Web Services), a transferência internacional e os seus direitos sem conta.

**O que mudou da versão 1.0 para a 1.1:**

- o aviso informa que o serviço de licenças guarda, em UTC, a data e a hora da emissão de cada licença e a data e a hora da primeira ativação de um computador com ela;
- as consultas ao manifesto de atualização no GitHub, no Windows e no macOS (na verificação da versão mínima exigida), passam a constar na tabela do que a versão gratuita envia;
- no Windows, a atualização é instalada quando você sai do DeckTech (Sair na bandeja), e não mais quando fecha o aplicativo;
- a regra de versão mínima está ativa a partir da versão 0.1.2 do aplicativo;
- a frase sobre a guarda do registro da venda diz agora "no mínimo 5 anos" e explica o que acontece depois desse prazo: o serviço apaga o hash do e-mail (`sub`) das licenças canceladas e mantém os demais dados do registro; o registro de uma licença que continua ativa permanece enquanto ela existir, porque a licença precisa dele para continuar funcionando e para que você peça o código de novo, gerencie aparelhos ou peça um código novo;
- os registros de acesso na nuvem do DeckTech (complemento Alexa) são guardados por 6 meses e apagados automaticamente após 186 dias, em prazo distinto dos 183 dias dos registros de acesso em decktech.com.br/pro.

**O que mudou da versão 1.1 para a 1.2:**

- o aviso descreve a câmera do celular, o vMix e os Atalhos da Apple;
- a verificação da licença também acontece cerca de uma vez a cada 6 horas enquanto o DeckTech está aberto;
- o aviso corrige a frase sobre o código da licença, que é enviado na ativação;
- o aviso informa que a conexão com a Alexa ainda não está aberta aos clientes e o que o botão de teste de certificação envia;
- passam a constar os registros de contestações e estornos, a resposta automática do e-mail de contato, a Meta na lista de fornecedores, o consentimento de marketing no Google e o link de doação;
- a janela do DeckTech no Windows pode mostrar o ícone de sites públicos (Google ou GitHub), com a mesma regra de domínio do painel do celular; atalhos da sua rede local continuam com letra.

O responsável por este aviso (o controlador, na LGPD) é Produtora MaxVision, CNPJ 38.386.434/0001-44, Diadema/SP. Endereço do fornecedor: Rua Orense, 41, Diadema/SP, Brasil. Para qualquer assunto de privacidade, inclusive para exercer os seus direitos, escreva para [contato@decktech.com.br](mailto:contato@decktech.com.br) e identifique a mensagem como assunto de privacidade. A MaxVision é um agente de tratamento de pequeno porte e não nomeou encarregado pelo tratamento de dados pessoais, conforme a Resolução CD/ANPD nº 2/2022. Esse e-mail é o canal de comunicação com os titulares dos dados.

## Em resumo

O DeckTech não tem conta e não tem telemetria da Produtora MaxVision. A versão gratuita funciona na sua rede local e só usa a internet para as consultas listadas abaixo (incluindo o manifesto de atualização que o DeckTech busca no GitHub no Windows e no macOS). O DeckTech PRO acrescenta uma compra, uma ativação da licença, verificações em segundo plano e, se você quiser, o complemento para a Alexa. Cada um deles está descrito abaixo: o que sai da sua rede, para quem, para quê e por quanto tempo.

## O que a versão gratuita envia

| Quando | O que o DeckTech faz | Para onde | O que vai junto |
|---|---|---|---|
| No Windows, ao iniciar com internet e quando o painel pergunta se há versão nova (no máximo uma vez a cada 10 minutos) | Consulta a página da última versão | GitHub | Uma conexão segura comum, sem conta, código de acesso, lista de apps ou configurações. O GitHub vê os dados técnicos normais da conexão, como o endereço IP |
| No macOS, quando a janela principal abre e quando você pede | Busca o manifesto de atualização, um arquivo público com assinatura digital, para ver se há versão nova | GitHub | A identificação do programa (`DeckTech-update/1`) e os dados técnicos da conexão |
| No macOS, quando o DeckTech abre e enquanto ele ainda precisa conferir se há uma versão mínima exigida: cerca de a cada 60 segundos, inclusive com a tela de atualização obrigatória aberta, com a exigência adiada (por exemplo, durante uma transmissão ao vivo, com um celular em uso, quando você escolheu continuar hoje ou quando a versão nova ainda não chegou ao seu computador) e quando a exigência não pôde ser confirmada, vem de uma verificação antiga, guardada sem internet, ou está há 30 dias sem ser verificada (o DeckTech mostra um aviso). Na abertura, a consulta se repete a cada cerca de 5 segundos se o DeckTech ainda não sabe se o OBS está transmitindo ou gravando durante uma exigência de atualização ativa | Busca o manifesto de atualização, um arquivo público com assinatura digital, para decidir se exige uma versão mínima | `raw.githubusercontent.com` (GitHub) | A identificação do programa (`DeckTech-update/1`), sem conta, licença, lista de apps, configurações nem outros dados pessoais. O GitHub vê só o pedido seguro (HTTPS) e os dados técnicos normais da conexão, como o endereço IP |
| No Windows, de 30 a 90 segundos depois de o DeckTech iniciar e, depois, cerca de a cada 6 horas (se falhar, de novo em 15 minutos, em 1 hora e em 6 horas) | Busca o manifesto de atualização, um arquivo público com assinatura digital, para decidir se oferece uma atualização e se exige uma versão mínima | `raw.githubusercontent.com` (GitHub) | A identificação do programa (`DeckTech-update/1`), sem conta, licença, lista de apps, configurações nem outros dados pessoais. O GitHub vê só o pedido seguro (HTTPS) e os dados técnicos normais da conexão, como o endereço IP |
| No Android, quando você toca em atualizar | Baixa o instalador da versão nova | GitHub | O pedido de download e os dados técnicos da conexão |
| No macOS, quando você escolhe instalar uma atualização | Baixa o arquivo da versão nova | GitHub | O pedido de download e os dados técnicos da conexão |
| No Windows, quando há versão nova | Baixa o instalador e o instala quando você sai do DeckTech (Sair na bandeja) ou pelo botão de atualizar | GitHub | O pedido de download e os dados técnicos da conexão |
| Ao exibir atalhos de sites no painel do celular | Busca o ícone do site | Serviço de ícones do Google, ou arquivos do GitHub nos atalhos do GitHub; o ícone do próprio site é uma alternativa | O domínio do site (Google) ou o endereço do ícone, e os dados técnicos da conexão |
| No Windows, ao exibir atalhos de sites na janela do DeckTech | Busca o ícone do site | Serviço de ícones do Google ou arquivos do GitHub nos atalhos do GitHub | Só o domínio do endereço (Google) ou o endereço do ícone; endereços da sua rede local não são consultados |
| No macOS, ao exibir atalhos de sites | Busca a página do site e os ícones | O site, os endereços de ícones que ele indica e, para alguns sites conhecidos, um endereço fixo de ícone | O endereço pedido e os dados técnicos da conexão |
| Quando você abre sites e links pelo DeckTech | Abre o site ou o link | O site que você abriu | O que o navegador e o site normalmente trocam; vale a política de cada site |

Na janela do DeckTech no Windows, atalhos de sites públicos usam as consultas da tabela; atalhos da sua rede local continuam com a letra. O DeckTech não envia à Produtora MaxVision conta, código de acesso, lista de apps, configurações nem dados de uso. A verificação de atualizações está descrita na seção própria abaixo.

## O que o PRO envia

| Recurso | O que sai da sua rede | Para quem | Quando |
|---|---|---|---|
| Compra | O que você digitar na página de pagamento (por exemplo, e-mail, nome, país e dados do meio de pagamento) | Stripe | Na compra |
| Entrega da licença | O seu e-mail e o código da licença, para enviar a mensagem | Resend, provedor de e-mail | Depois do pagamento e quando você pedir o reenvio |
| Ativação | O código da licença, uma chave pública criada no seu computador para esse fim, a versão do DeckTech e o tipo de sistema (Windows ou macOS) | Serviço de licenças da MaxVision, na Cloudflare | Uma vez por computador |
| Verificações | Um número aleatório que identifica a vaga do computador, um contador, a versão do DeckTech, o tipo de sistema e uma assinatura feita no computador | Serviço de licenças da MaxVision, na Cloudflare | Enquanto o DeckTech está aberto e há internet: cerca de uma vez a cada 6 horas (se falhar, de novo em 1, 6 e 24 horas), ao iniciar quando já passou esse intervalo ou quando o PRO está pausado, e quando você clica em "Verificar agora" |
| Liberar ou trocar vagas | O número aleatório da vaga e a quantidade de vagas de celulares | Serviço de licenças da MaxVision, na Cloudflare | Quando você libera ou troca |
| Gerenciar vagas pelo site | O e-mail que você digitar, só para receber um link de uso único | Serviço de licenças da MaxVision, na Cloudflare; e-mail pela Resend | Quando você pedir |
| Complemento para a Alexa (só se você ativar) | O código da licença e a prova da ativação do computador (uma vez), a versão do DeckTech, o nome, o tipo e o código das ações que você liberar para a Alexa, o estado ligado ou desligado da gravação e da transmissão, e os comandos recebidos | Nuvem da MaxVision, na Cloudflare, e adaptador na Amazon Web Services. A Amazon trata o que você diz à Alexa | Enquanto o complemento estiver ativo |
| Home Assistant, "Aparecer no Home Assistant", Philips Hue, vMix, Atalhos da Apple e pedidos de fora | Nada vai para a MaxVision. Os dados vão para o que você configurar: o seu Home Assistant, o seu servidor de mensagens, a sua ponte Hue, o seu vMix. Um Atalho da Apple faz o que você tiver programado nele | Esses serviços, no endereço que você informar, que pode estar fora da sua rede | Quando você usa |

As conexões desta tabela só acontecem quando você compra, ativa ou usa o PRO. O DeckTech PRO não tem conta de usuário: depois da compra, a MaxVision não pede cadastro nem senha para o PRO funcionar. O complemento para a Alexa só usa a nuvem do DeckTech se você o ativar.

## Verificação de atualizações

O DeckTech verifica se há versão nova ao iniciar com internet (no Windows, também cerca de uma vez a cada 6 horas enquanto está aberto), consultando o GitHub, onde as versões são publicadas, como descrito na primeira tabela. No Windows, o DeckTech baixa a atualização do GitHub e a instala quando você sai do DeckTech (Sair na bandeja) ou pelo botão de atualizar; no macOS e no Android, a instalação continua dependendo da sua confirmação. No Windows e no macOS, o DeckTech também busca no GitHub o manifesto de atualização, como descrito na primeira tabela. O GitHub pode registrar dados técnicos dessas conexões, como endereço IP, data, hora e agente do usuário, atuando como controlador independente conforme a sua [Declaração de Privacidade](https://docs.github.com/pt/site-policy/privacy-policies/github-general-privacy-statement). A Produtora MaxVision não recebe esses registros de forma individualizada, e o pedido não leva conta, licença, lista de apps nem dados de uso.

A MaxVision pode definir uma versão mínima do DeckTech por motivo de segurança, correção grave de defeito ou compatibilidade, nos termos do EULA. A partir da versão 0.1.2 do aplicativo, essa regra está ativa.

## No seu computador e na sua rede

O DeckTech funciona prioritariamente na rede local, sem conta e sem telemetria da Produtora MaxVision. O computador guarda a configuração principal, o código de acesso, a chave privada do certificado de segurança e, se você configurar, a senha do WebSocket do OBS (em `.obs-password`, legível só pela sua conta de usuário). A senha do OBS nunca é devolvida aos clientes. Os clientes recebem os dados necessários ao painel e guardam a sessão; o Android também guarda o endereço do computador e o código de segurança do certificado. A chave privada do certificado não é enviada aos clientes. Esses dados trafegam somente entre os dispositivos que você conectar à sua rede local.

No DeckTech PRO, o computador guarda também o código da licença, a prova da ativação e, cifrados, as senhas e os códigos de acesso das integrações que você configurar (por exemplo, o acesso ao seu Home Assistant). O código da licença é enviado à MaxVision na ativação, como mostra a tabela do PRO, e, se você ativar o complemento para a Alexa, no registro dele. Os acessos às integrações ficam no computador e não são enviados à MaxVision.

## Câmera do celular (PRO)

- **O que é capturado:** só o vídeo da câmera do celular, sem áudio. A câmera abre no celular quando você toca para iniciar.
- **Permissões:** o celular pede a sua permissão para usar a câmera. O envio só começa depois que você autoriza o pedido no computador.
- **Para onde vai:** do celular para o seu computador com Windows, pela sua rede local, sem servidor no meio. O computador publica a imagem como fonte NDI®. Enquanto durar, qualquer programa NDI® dessa rede consegue ver a imagem.
- **O que fica guardado:** o DeckTech não grava o vídeo, e a MaxVision não o recebe. O celular guarda no próprio aparelho as suas escolhas da câmera, como o lado, a qualidade e a lente. Programas NDI® de outras empresas podem gravar o que recebem; vale a regra de cada um.
- **Quando para:** quando você encerra, ou quando o DeckTech sai da tela do celular: o app desliga a câmera e o envio termina. Para continuar, toque para iniciar de novo.
- **Quem aparece na imagem:** avise as pessoas que puderem ser filmadas. O uso da imagem é de sua responsabilidade.
- **Onde funciona:** pelo app DeckTech para Android. No iPhone, a câmera ainda não está disponível.

## Compra do DeckTech PRO

- **Quando você clica em comprar**, sai do site da MaxVision e vai para a página de pagamento da Stripe, que tem política e cookies próprios. A MaxVision não recebe os dados do cartão.
- **Dados:** o que a página de pagamento pedir (por exemplo, e-mail, nome, país e dados do meio de pagamento, e o endereço IP). A MaxVision vê o e-mail e o estado do pagamento no painel da Stripe, e recebe da Stripe avisos de pagamento, estorno e contestação. A Stripe guarda os dados do pagamento pelo prazo que a lei exige dela, conforme a [política da Stripe](https://stripe.com/privacy#security-and-retention).
- **O que o serviço de licenças da MaxVision guarda:** o identificador da licença, os identificadores da sessão e do pagamento na Stripe, um hash com chave do e-mail guardado como `sub` (não o e-mail em claro), o código da licença emitido, a data e a hora, em UTC, da emissão e da primeira ativação de um computador com aquele código da licença (um código novo, emitido a pedido, tem as suas próprias), outras datas, o estado (ativa, cancelada ou em contestação) e se o e-mail foi enviado. O e-mail em si não é guardado nesse serviço nem escrito nos seus registros. Esse valor embaralhado ainda é dado pessoal, porque a MaxVision consegue recalculá-lo a partir do e-mail; por isso o tratamos como tal.
- **Contestações e estornos:** o serviço guarda também o registro das contestações e dos avisos de suspeita de fraude recebidos da Stripe, com os identificadores, a data, o estado e a indicação de que o motivo é fraude, e o registro dos estornos, com os identificadores, a data, o valor, a moeda e o estado. Os avisos de suspeita de fraude são guardados por, no máximo, 5 anos; os demais registros ficam junto com o registro da venda.
- **Resend:** recebe o seu e-mail e o código da licença para enviar a mensagem, e pode guardar registros do envio conforme a [política da Resend](https://resend.com/security/gdpr).
- **Para quê:** vender, entregar a licença, reenviá-la quando você pedir, cancelá-la em caso de devolução total do pagamento ou contestação perdida, e atender você.
- **Desistência pela página:** o e-mail informado é usado para enviar imediatamente, pela Resend, um recibo e um link de confirmação, como exige o Decreto 7.962/2013 (art. 5º, § 4º). Por 30 minutos, o serviço guarda o `sub` do comprador (hash com chave do e-mail) e o resumo criptográfico do link; o resumo é apagado quando o link é usado ou, se não for, na próxima manutenção depois que expira (a rotina roda a cada 10 minutos). O e-mail e o link em si não são guardados. Depois da confirmação, fica registrado o pedido, com a data, os identificadores da compra e do estorno e o estado do processamento, sem o e-mail. Esse registro permite devolver o pagamento pela Stripe, cancelar a licença e comprovar que o pedido foi atendido, e é mantido por 5 anos, como o registro da venda. Base legal: cumprimento de obrigação legal (LGPD, art. 7º, II; Código de Defesa do Consumidor, art. 49; Decreto 7.962/2013, art. 5º) e execução de contrato (art. 7º, V). Se o pedido for confirmado enquanto há uma contestação do pagamento em análise, o registro dele guarda também o `sub` (hash com chave do e-mail), pelo mesmo prazo.
- **Por quanto tempo:** o registro da venda (a licença, os identificadores do pagamento na Stripe, as datas e o estado) é mantido por, no mínimo, 5 anos, contados do início do ano seguinte ao da compra, mesmo que a licença seja cancelada (Código Tributário Nacional, art. 173; Código de Defesa do Consumidor, art. 27; LGPD, art. 16, I). Depois desse prazo, o registro de uma licença que continua ativa permanece enquanto ela existir, porque a licença precisa dele para continuar funcionando e para que você peça o código de novo, gerencie aparelhos ou peça um código novo. O serviço apaga o `sub` (o hash com chave do e-mail) das licenças canceladas. A rotina diária faz isso e, se houver muitas, o restante é apagado nos dias seguintes. Os outros dados do registro da venda continuam, sem o hash do seu e-mail. Quando um código foi trocado por um novo, o prazo conta da compra original, e a licença só é considerada cancelada se a última da sequência estiver cancelada. O `sub` de uma licença ativa ou em contestação nunca é apagado. Os demais dados desta seção ficam enquanto a licença existir. Apagamos a pedido verificado tudo o que a lei não nos obriga a guardar.
- **Base legal:** execução de contrato (LGPD, art. 7º, V), para vender e entregar a licença; cumprimento de obrigação legal ou regulatória (art. 7º, II), para guardar o registro da venda e os documentos fiscais.
- **Limite de pedidos:** nos pedidos de reenvio da licença, de gerenciamento de aparelhos e de desistência, o serviço guarda, por dia, um contador ligado ao valor embaralhado do e-mail digitado, só para limitar abusos (legítimo interesse, LGPD, art. 7º, IX). Esse contador é apagado depois de 30 dias.

## Ativação, verificações e vagas

- **Dados enviados:** os da tabela do PRO. A chave pública é gerada pelo DeckTech no seu computador; a chave privada fica lá e nunca sai. O DeckTech não envia o nome do computador, o número de série nem identificadores do equipamento. Celulares e tablets não enviam nada ao serviço de licenças: quem controla as vagas deles é o computador.
- **O que o serviço de licenças guarda:** o número aleatório da vaga, o identificador da licença, a chave pública do computador, a quantidade de vagas de celulares, um contador, o estado da vaga (ativa, liberada ou cancelada), o tipo de sistema, a versão do DeckTech, e os dias (sem hora) da ativação, da última verificação (no máximo uma vez por dia) e da liberação. Guarda também um registro de eventos de vagas (tipo e dia) para aplicar os limites de ativação. Um valor embaralhado do link de uso único enviado por e-mail fica guardado por 30 minutos.
- **Para quê:** contar os aparelhos do plano, aplicar o limite de aparelhos, saber se a licença foi cancelada e evitar o uso do mesmo código por muitas pessoas.
- **Por quanto tempo:** enquanto a licença existir; uma vaga liberada é apagada 180 dias depois da liberação; o registro de eventos de vagas é guardado por 400 dias.
- **Endereço IP:** a Cloudflare processa o endereço IP para entregar a conexão. Para limitar abusos, o serviço de licenças usa o endereço IP como chave de contagem de pedidos por alguns minutos (cerca de 5) e não o escreve nos registros de funcionamento do serviço. O endereço IP também é guardado como registro de acesso, descrito na seção "Registros de acesso".
- **Base legal:** execução de contrato (LGPD, art. 7º, V); prevenção de fraude e de uso indevido da licença, como finalidade informada (art. 6º, I) e, para os limites contra abuso, legítimo interesse (art. 7º, IX).

## Registros de acesso

- **Escopo da nuvem Alexa:** a nuvem do DeckTech também guarda o endereço IP, a data e a hora em UTC e o tipo de serviço somente para o aplicativo do computador e a página de conexão com a Alexa (operações validadas do computador, formulários válidos de conexão e conexão concluída). Pedidos dos servidores da Amazon ou do adaptador na AWS, incluindo comandos Alexa e trocas de acesso, não geram registros de acesso do usuário. Verificações de funcionamento, desafios sem armazenamento, páginas desconhecidas, métodos incorretos e pedidos recusados não geram registros de acesso na nuvem. Esses registros não guardam conteúdo do pedido, parâmetros nem códigos de acesso. Por 6 meses. A rotina automática da nuvem do DeckTech apaga esses registros após 186 dias, inclusive após remover o computador do serviço. O acesso restrito é o descrito em "Quem pode ver", abaixo.

- **O que é guardado (decktech.com.br/pro):** a cada uso das páginas e dos serviços do endereço decktech.com.br/pro (compra concluída, recuperação da licença, desistência, gerenciamento de aparelhos, ativação sem internet, as conexões do DeckTech para ativar, verificar e liberar a licença, e os avisos de pagamento da Stripe), o serviço de licenças da MaxVision guarda o endereço IP, a data e a hora (em UTC) e o tipo de página ou serviço usado. Não guarda e-mail, conteúdo do pedido, código da licença nem o endereço completo com parâmetros.
- **Para quê e base legal:** cumprimento de obrigação legal (LGPD, art. 7º, II). O Marco Civil da Internet (Lei 12.965/2014, art. 15) manda o provedor de aplicações de internet constituído como pessoa jurídica, que exerce a atividade de forma organizada, profissional e com fins econômicos, guardar os registros de acesso, sob sigilo, em ambiente controlado e seguro, por 6 meses.
- **Por quanto tempo (decktech.com.br/pro):** 6 meses. A rotina automática do serviço de licenças apaga esses registros com mais de 183 dias.
- **Quem pode ver:** nenhuma página nem serviço do site mostra esses registros. Ficam em banco de dados criptografado (Cloudflare D1) e só a MaxVision, que o administra, tem acesso. A MaxVision só os entrega a terceiros por ordem judicial (Lei 12.965/2014, arts. 10, § 1º, e 15, § 3º). A autoridade policial ou administrativa e o Ministério Público podem pedir, como medida cautelar, que sejam guardados por mais tempo (art. 15, § 2º); a entrega continua dependendo de ordem judicial.

## Complemento para a Alexa

- **Disponibilidade:** a conexão com a Alexa ainda não está aberta aos clientes: ela aguarda a certificação da Amazon, e ainda não dá para conectar a sua conta da Alexa ao DeckTech. O cartão da Alexa tem, em "Avançado", o botão "Ativar para teste de certificação". Se você o usar, o computador se registra na nuvem do DeckTech e envia o que esta seção descreve, além do recibo da última verificação da licença (e, depois, do recibo de cada nova verificação), de uma assinatura feita no computador e do código de idioma do sistema (por exemplo, pt-BR).
- **Só se você ativar.** O complemento é opcional. O DeckTech gratuito, e o PRO sem o complemento, não usam a nuvem do DeckTech.
- **Dados enviados quando você ativa:** o código da licença e a prova da ativação do computador (usados uma vez no registro; a nuvem guarda apenas valores embaralhados do identificador da licença e do identificador da vaga), a versão do DeckTech, e o nome, o tipo e o código de cada ação que você liberar para a Alexa. O nome é um texto que você escreve e pode conter dados pessoais.
- **O que a nuvem guarda:** o identificador do computador na nuvem, um valor embaralhado da chave dele, o valor embaralhado do identificador da licença, o estado, as datas de criação e da última conexão (gravada no máximo uma vez por hora), a versão do DeckTech, as ações liberadas (nome e tipo), as ligações com a Alexa (identificador, data de criação e dia do último uso, e valores embaralhados dos códigos de acesso), o estado ligado ou desligado da gravação e da transmissão, e, por 10 minutos, um registro para não repetir o mesmo comando. Não guardamos histórico de comandos.
- **Quando você pede algo à Alexa:** a Alexa envia o pedido ao adaptador, que o repassa à nossa nuvem como o código de uma ação, não como o texto falado, e a nuvem o repassa ao seu computador. A MaxVision não recebe a sua conta, e-mail ou senha da Amazon.
- **Endereço IP:** a Cloudflare o processa para entregar a conexão. Para limitar tentativas de abuso, a nuvem usa uma versão embaralhada do IP, com chave que muda todo dia, por até 24 horas. Separadamente, os registros de acesso somente do aplicativo do computador e da página de conexão com a Alexa guardam o IP real por 6 meses (exclusão após 186 dias), conforme o art. 15 do Marco Civil da Internet. Pedidos dos servidores da Amazon e do adaptador na AWS ficam excluídos; remover o computador não apaga esses registros sujeitos à retenção legal.
- **Amazon:** a Amazon trata o que você diz à Alexa e os nomes das ações, como controladora independente, conforme a [política de privacidade dela](https://www.amazon.com/gp/help/customer/display.html?nodeId=GX7NJQ4ZB8MHFRNJ). O adaptador do complemento roda na Amazon Web Services (região Leste dos EUA, Norte da Virgínia), vê os códigos de acesso e os códigos das ações em trânsito e não guarda histórico de comandos.
- **Por quanto tempo:** enquanto a conexão existir. Conexões do computador sem uso por 180 dias são apagadas; ligações com a Alexa sem uso por 365 dias também. Você apaga tudo, exceto os registros de acesso, guardados por lei por 6 meses (art. 15 do Marco Civil da Internet), a qualquer momento, no DeckTech, em "Esquecer este computador".
- **Base legal:** execução de contrato (LGPD, art. 7º, V), porque o complemento faz parte da licença; legítimo interesse (art. 7º, IX) para os limites contra abuso.

## Integrações locais

Home Assistant, "Aparecer no Home Assistant", Philips Hue, vMix, Atalhos da Apple e os pedidos de fora do DeckTech não passam pela MaxVision. O DeckTech se conecta ao endereço que você informar: o seu Home Assistant, o seu servidor de mensagens, a sua ponte Hue e o computador com o vMix. Quem escolhe esse endereço é você, e ele pode estar fora da sua rede; então os dados trafegam até lá pela internet e passam a seguir as regras de quem os recebe. Os Atalhos da Apple rodam no seu Mac ou no iPhone em que você toca. O DeckTech não usa o serviço da Philips Hue que localiza pontes pela internet: a ponte é encontrada na sua rede local ou pelo endereço que você digitar. As senhas e os códigos de acesso desses serviços ficam guardados, cifrados, só no seu computador. Os endereços e o nome de usuário do servidor de mensagens ficam no arquivo de configurações do PRO, também só no seu computador, sem cifra. O DeckTech não usa senha para o vMix.

Os pedidos de fora (por exemplo, de um atalho do iPhone ou de uma regra do Home Assistant) chegam ao seu computador pela rede local e só executam as ações que você liberar, com um código de acesso que você cria. Em conexões sem criptografia, esse código pode ser lido por outros aparelhos da mesma rede; use somente em rede confiável e revogue o código se desconfiar.

## Fornecedores e seus papéis

| Fornecedor | Para quê | Papel | Política |
|---|---|---|---|
| Stripe | Pagamento e estorno | Controladora independente para os dados de pagamento; a MaxVision recebe o resultado | [Política da Stripe](https://stripe.com/br/privacy) |
| Resend | Envio do e-mail com a licença | Operadora | [Política da Resend](https://resend.com/legal/privacy-policy) |
| Cloudflare | Hospedagem do site, serviço de licenças, nuvem do complemento para a Alexa, recebimento do e-mail de contato | Operadora | [Política da Cloudflare](https://www.cloudflare.com/privacypolicy/) |
| Amazon Web Services | Adaptador do complemento para a Alexa | Operadora | [Política da AWS](https://aws.amazon.com/privacy/) |
| Amazon (Alexa) | Voz e nomes das ações | Controladora independente | [Política da Amazon](https://www.amazon.com/gp/help/customer/display.html?nodeId=GX7NJQ4ZB8MHFRNJ) |
| GitHub | Versões e atualizações; relatos públicos | Controlador independente | [Declaração do GitHub](https://docs.github.com/pt/site-policy/privacy-policies/github-general-privacy-statement) |
| Google | Ícones de sites no painel do celular e na janela do DeckTech no Windows (a janela não consulta endereços da sua rede local) | Controlador independente | [Política do Google](https://policies.google.com/privacy?hl=pt-BR) |
| Google (Analytics e Tag Manager) | Medição de audiência do site | Operadora | [Política do Google](https://policies.google.com/privacy?hl=pt-BR) |
| Stape | Hospedagem do servidor de tags do site (server.decktech.com.br) | Operadora | [Política da Stape](https://stape.io/privacy-policy) |
| Meta | Medição de campanhas e anúncios do site, só com consentimento | Trata os dados conforme a própria política | [Política da Meta](https://www.facebook.com/privacy/policy/) |

As mensagens enviadas para contato@decktech.com.br chegam pelo serviço de encaminhamento de e-mail da Cloudflare até a caixa da MaxVision. Quem escreve para esse endereço pode receber uma confirmação automática, enviada pela Cloudflare. Para não repetir a confirmação no mesmo dia, o serviço guarda por 24 horas um resumo criptográfico do endereço do remetente; uma rotina de hora em hora apaga os vencidos (legítimo interesse, LGPD, art. 7º, IX).

## Transferência internacional

Esses fornecedores podem tratar dados fora do Brasil, em especial nos Estados Unidos: a rede da Cloudflare é global, e o adaptador do complemento para a Alexa roda na região Leste dos EUA da Amazon Web Services. Base: transferência necessária para a execução do contrato (LGPD, art. 33, IX, combinado com o art. 7º, V), ou garantias contratuais (art. 33, II), conforme o fornecedor. Os dados de medição enviados ao Google Analytics também podem ser tratados pelo Google e pela Stape fora do Brasil.

## Seus direitos, sem conta

A LGPD (Lei 13.709/2018, art. 18) garante a você, a qualquer momento e mediante requisição: confirmar se tratamos dados seus; acessar os dados; corrigir dados incompletos, inexatos ou desatualizados; pedir a anonimização, o bloqueio ou a eliminação de dados desnecessários, excessivos ou tratados em desconformidade com a lei; pedir a portabilidade a outro fornecedor; pedir a eliminação dos dados tratados com o seu consentimento; saber com quais entidades compartilhamos os dados; saber que pode não dar consentimento e quais as consequências; e revogar o consentimento.

Os dados que a lei obriga a MaxVision a guardar (o registro da venda e os registros de acesso) não podem ser apagados antes do fim do prazo legal (LGPD, art. 16, I).

Como o DeckTech não tem conta, a MaxVision não tem um cadastro seu. Para exercer os seus direitos:

- escreva para [contato@decktech.com.br](mailto:contato@decktech.com.br) com o assunto "Privacidade", a partir do e-mail usado na compra; calculamos o valor embaralhado desse e-mail e procuramos a compra e os computadores ligados à licença; você não precisa enviar documentos;
- se você ativou o complemento para a Alexa, pode apagar tudo, exceto os registros de acesso, guardados por lei por 6 meses (art. 15 do Marco Civil da Internet), no próprio DeckTech, em "Esquecer este computador", ou pedir por e-mail informando o código do computador que o DeckTech mostra;
- a confirmação de que tratamos os seus dados ou o acesso a eles é dada de forma simplificada, na hora, ou por declaração completa em até 15 dias, contados do pedido (LGPD, art. 19);
- pedidos sobre dados que estão na Stripe, na Resend, na Amazon, no GitHub ou no Google também podem ser feitos a elas;
- o titular também pode peticionar contra o controlador perante a Autoridade Nacional de Proteção de Dados (LGPD, art. 18, § 1º).

## Crianças

O DeckTech não é dirigido a crianças.

## Este site

O site decktech.com.br é hospedado na Cloudflare, que processa dados técnicos das requisições, como endereço IP, para entregar e proteger o site, conforme a [Política de Privacidade da Cloudflare](https://www.cloudflare.com/privacypolicy/). O Google Tag Manager e o Google Analytics são carregados em todas as visitas, conforme a seção "Medição de audiência" abaixo. Sem consentimento de marketing, as páginas não carregam recursos de rastreamento de marketing de terceiros; a Cloudflare pode definir cookies técnicos próprios de segurança conforme a política dela. O Cloudflare Web Analytics mede visitas ao site sem cookies e sem identificar o visitante. As preferências de tema e idioma ficam salvas apenas no seu navegador. Os links para a compra levam à página de pagamento da Stripe, e os links para o GitHub (Issues, Discussions e versões) levam a páginas do GitHub; o que você publicar lá fica público e segue os termos e a política de privacidade do GitHub. A página de apoio ao projeto tem um link de doação voluntária que leva a uma página de pagamento da Stripe.

## Medição de audiência

O site usa o Google Analytics 4, carregado pelo Google Tag Manager, para entender como o site é usado: páginas vistas, a visualização da seção de preços e cliques em baixar, em comprar o DeckTech PRO e em links para outros sites. As medições passam por um servidor de tags próprio do DeckTech, no endereço server.decktech.com.br (hospedado pela Stape, atrás da Cloudflare), antes de chegar ao Google. O servidor recebe o endereço IP do visitante e o repassa ao Google Analytics truncado (o último número é zerado), apenas para identificar país e região; o endereço completo não é repassado.

Enquanto você não escolhe, e se recusar a medição do site, o Google Analytics recebe somente medições sem cookies, que não identificam você nem ligam suas visitas entre si. Se você aceitar a medição do site, o Google Analytics usa cookies próprios (`_ga` e `_ga_*`, definidos no seu navegador pela tag do Google) para reconhecer o mesmo navegador entre visitas. A base legal desses cookies é o seu consentimento (LGPD art. 7º, I). Os dados de eventos ficam na propriedade do Google Analytics por 14 meses.

Recusar é tão fácil quanto aceitar, e você pode mudar ou retirar a escolha em "Preferências de cookies", no rodapé, ou pela [página inicial](https://decktech.com.br/?cookies=1). A escolha fica apenas no seu navegador por 12 meses. A retirada interrompe a medição seguinte com cookies e remove os cookies que o site consegue ler; não apaga medições já enviadas.

Se você aceitar a medição do site e comprar o DeckTech PRO, o link de pagamento da Stripe leva um código formado pelos identificadores do Google Analytics do seu navegador e da sua visita (cliente e sessão), para ligar a compra confirmada à visita. O serviço de licenças da MaxVision envia a compra confirmada ao Google Analytics pelo servidor de tags somente nesse caso; sem esse consentimento a compra não é medida. O Google trata essas medições conforme a [Política de Privacidade do Google](https://policies.google.com/privacy?hl=pt-BR).

## Cookies opcionais de marketing

O site usa o Meta Pixel, somente com seu consentimento (LGPD art. 7º, I), para medir visitas e cliques em baixar, medir campanhas publicitárias e personalizar anúncios. Quando você aceita os cookies de marketing, o site também informa ao Google que permite o armazenamento para publicidade, o envio de dados do usuário para publicidade e a personalização de anúncios. Se você recusar, essas três permissões ficam negadas. Nenhum recurso da Meta é carregado antes de você aceitar os cookies de marketing. Após o aceite, o Pixel usa o cookie próprio `_fbp`, com duração de 90 dias, conforme a [Política de Cookies da Meta](https://www.facebook.com/privacy/policies/cookies/). A Meta Platforms recebe os eventos de visita e de download e informações relacionadas ao navegador, conforme a [Política de Privacidade da Meta](https://www.facebook.com/privacy/policy/); isso pode envolver transferência internacional e tratamento fora do Brasil. Recusar é tão fácil quanto aceitar, e você pode retirar o consentimento em "Preferências de cookies" no rodapé. A escolha fica apenas no seu navegador por 12 meses, separadamente da duração do cookie. A retirada interrompe o rastreamento seguinte e remove os cookies próprios do Pixel; não desfaz informações já enviadas à Meta após o aceite nem remove cookies nos domínios da Meta.

## Issues e relatos no GitHub

Ao abrir Issues, Discussions ou relatos privados de vulnerabilidade, você fornece ao GitHub e aos mantenedores o conteúdo e os dados de perfil que decidir publicar. Não inclua certificados privados, códigos de acesso, senhas, códigos de licença, endereços pessoais ou logs não revisados.

## Alterações deste aviso

A Produtora MaxVision pode alterar este aviso. A nova versão será publicada nos canais oficiais com a data de vigência.

## Contato

Para dúvidas sobre privacidade, escreva para [contato@decktech.com.br](mailto:contato@decktech.com.br) e identifique a mensagem como assunto de privacidade. O uso do DeckTech PRO é regido pelos [Termos do DeckTech PRO](https://decktech.com.br/termos-pro) e o uso do DeckTech pelo Contrato de Licença de Uso (EULA).
