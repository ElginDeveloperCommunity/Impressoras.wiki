# Atualização Windows Prolific Elgin i9 / i9 Full - Passo a Passo completo

## Atualizar o Windows Prolific

* Acessar o gerenciador de dispositivos
* Selecionar a impressora que está com a mensagem `This is not prolific...` com o botão direito, e selecionar a opção `Atualizar Driver`
* Uma nova janela será aberta, selecionar `Procurar drivers no meu computador`
* Selecione a opção `Permitir que eu escolha em uma lista de drivers disponíveis em meu computador`
* Na página que aparecer, se a checkbox `Mostrar hardware compatível` estiver selecionada, desmarque a checkbox.
* Na listbox `Fabricante` selecione `Prolific`, na listbox `Modelo` selecione `Prolif USB-to-Serial Comm Port Versão: 3.8.40.0 [16/09/2022]` e clique em `Avançar`
* Aguarde e clique em `Fechar`
* Agora no gerenciador de dispositivos a mensagem deveria mudar, mostrando a porta COM em que a impressora está conectada

## Teste da Impressora com Porta COM

* Abra o `Elgin Utility` que pode ser baixado [aqui, ELGINUtilitySetup](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin/i9/Utilit%C3%A1rios)
* Clique em `Adicionar Impressora`
* Selecione a Impressora e a porta COM que aparece no gerenciador de dispositivos e clique em `OK`
* Clique em `Teste de conexão`
* Se aparecer uma message box com a mensagem "Conexão bem sucedida", parabéns, você atualizou o seu windows profilic com sucesso.

## Mudar Impressora para Porta USB

* Execute o Elgin Utility
* Selecione a Impressora como Porta COM
* Selecione o botão `Configurações avançadas`
* Uma nova janela será aberta, agora selecione `Configurações Porta USB`
* Outra janela será aberta, selecione a opção `USB` e clique em `Configurações`
* Você irá ouvir um beep da impressora e uma message box dirá `Configurado com sucesso. Reinicie a impressora`
* Desligue e ligue a impressora para que ela seja reiniciada
* Observando no Gerenciador de Dispositivos, você vai perceber que a impressora já vai estar alterada para a aba `Controlador USB (barramento serial universal)`

## Teste da Impressora por Spooler
* Acesse o `Painel de Controle`
* Em `Hardware e Sons` selecione `Exibir impressoras e dispositivos`
* Selecione `Impressoras e Scanners`
* A sua impressora já deve aparecer nas opções, selecione a impressora
* Clique em `Imprimir página de teste`
