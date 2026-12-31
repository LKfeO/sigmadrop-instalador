<div align="center">

<img src="logo.png" width="120" alt="">

# Sigmadrop

**Mande arquivos direto para o PC dos seus amigos, pelo Radmin VPN.**

[**Baixar para Windows**](https://github.com/LKfeO/sigmadrop-instalador/releases/latest/download/Sigmadrop-Setup.exe) · [Passo a passo](#passo-a-passo) · [Configurações](#configurações) · [Atualizações](#atualizações) · [Problemas comuns](#problemas-comuns) · [Todas as versões](https://github.com/LKfeO/sigmadrop-instalador/releases)

<img src="tela.png" width="820" alt="Sigmadrop com a lista de amigos, um pedido de envio e as transferências">

</div>

## O que é

Arraste um arquivo em cima do nome do seu amigo. Ele aceita, e o arquivo aparece no PC dele.

- **Sem nuvem.** O arquivo não fica guardado em nenhum servidor.
- **Só entre amigos.** Só funciona quando os dois se adicionam, e quem recebe precisa aceitar cada envio.
- **Aguenta quedas.** O arquivo vai em partes. Se uma falhar, só ela é mandada de novo.
- **Dá para acompanhar.** Mostra a velocidade, o tempo que falta e quantas conexões estão abertas.

## O que você precisa

- Um PC com Windows 10 ou 11, de 64 bits.
- O [Radmin VPN](https://www.radmin-vpn.com/), que é gratuito, com os dois na mesma rede.
- O Sigmadrop aberto nos dois PCs na hora do envio.

## Passo a passo

### 1. Instale

1. Baixe o [instalador do Sigmadrop](https://github.com/LKfeO/sigmadrop-instalador/releases/latest/download/Sigmadrop-Setup.exe) e abra.
2. Se o Windows mostrar um aviso azul dizendo que protegeu o seu PC, clique em **Mais informações** e em **Executar assim mesmo**. Ele aparece porque o instalador não tem assinatura digital, que é paga.
3. Escolha se quer um atalho na área de trabalho e clique em **Instalar**.
4. Quando o Windows pedir permissão, aceite. Ela libera o Sigmadrop no firewall, só para a rede do Radmin VPN.

### 2. Mande um arquivo

1. Ligue o Radmin VPN e abra o Sigmadrop.
2. Clique na engrenagem, no canto de baixo, e abra **Adicionar amigos**. Copie o seu IP e mande para o seu amigo. Ele começa com 26.
3. Cole o IP dele no campo e clique em **Adicionar**. Ele precisa fazer o mesmo com o seu.
4. Quando a bolinha dele acender, arraste os arquivos em cima do nome. Para mandar para várias pessoas, solte no campo do meio, marque quem vai receber no quadradinho ao lado do nome e clique em **Enviar**.
5. Ele tem 2 minutos para clicar em **Aceitar** e escolher a pasta onde salvar.

Nas transferências, o que você mandou fica à direita e o que recebeu, à esquerda. Clique em um amigo para ver só as dele.

## Configurações

Clique na engrenagem, no canto de baixo da janela.

- **Perfil:** o nome que os seus amigos veem.
- **Envios:** escolher a pasta a cada arquivo ou usar sempre a mesma, aceitar automaticamente de quem você marcar e limitar a velocidade.
- **Histórico:** guardar a lista de transferências ou apagar.
- **Geral:** continuar aberto perto do relógio e abrir com o Windows. O Sigmadrop só recebe arquivos enquanto está aberto.
- **Aparência:** tema claro ou escuro, cor, tamanho e modo compacto.
- **Notificações:** quais avisos aparecem, e se têm som.

## Atualizações

O Sigmadrop avisa quando sai uma versão nova, e só atualiza se você clicar em **Atualizar agora**. Seus amigos continuam salvos. Para procurar na hora, clique na versão, no canto de baixo da janela.

Tem a 0.2.0 ou anterior? Ela não avisa: baixe o instalador uma vez.

## Problemas comuns

**O Radmin VPN não foi encontrado**<br>
Abra o Radmin VPN e confira se ele está ligado. O Sigmadrop percebe sozinho.

**Meu amigo aparece como "Falta ele te adicionar também"**<br>
Ele precisa adicionar o seu IP no Sigmadrop dele.

**Meu amigo não aparece online ou o envio não chega**<br>
Confira se os dois estão na mesma rede do Radmin VPN e se o firewall do Windows permite o Sigmadrop.

**Quero mandar uma pasta**<br>
Compacte a pasta antes: clique nela com o botão direito e escolha a opção de compactar em ZIP. Depois mande o arquivo.

**A velocidade fica em zero para quem manda**<br>
O seu amigo provavelmente está com uma versão antiga. Atualizem os dois.

## Desinstalar

No Windows, abra **Configurações > Aplicativos**, procure o Sigmadrop e clique em **Desinstalar**.

## Créditos

Este repositório tem só os instaladores. O instalador e o sistema de atualização foram adaptados do [Peagate](https://github.com/phbr13/peagate), de phbr13 e LKfeO, sob a licença [MIT](https://github.com/phbr13/peagate/blob/main/LICENSE).
