# Atualização Windows Prolific Elgin i9 / i9 Full - Passo a Passo completo

## Atualizar o Windows Prolific

* Acessar o gerenciador de dispositivos
* Selecionar a impressora que está com a mensagem `This is not prolific...` com o botão direito, e selecionar a opção `Atualizar Driver`
<img width='500px' src='https://user-images.githubusercontent.com/78883867/229385066-5d91ae2b-222c-4592-9135-8cc94f6f1a96.png' />


* Uma nova janela será aberta, selecionar `Procurar drivers no meu computador`
<img width='500px' src='https://user-images.githubusercontent.com/78883867/229385239-506ceaf1-d167-4c0b-aee2-18c09df903fe.png' />


* Selecione a opção `Permitir que eu escolha em uma lista de drivers disponíveis em meu computador`
<img width='500px' src='https://user-images.githubusercontent.com/78883867/229385262-16652cda-116c-40dd-896e-af8095791f1b.png' />


* Na página que aparecer, se a checkbox `Mostrar hardware compatível` estiver selecionada, desmarque a checkbox.
* Na listbox `Fabricante` selecione `Prolific`, na listbox `Modelo` selecione `Prolif USB-to-Serial Comm Port Versão: 3.8.40.0 [16/09/2022]` e clique em `Avançar`
<img width='500px' src='https://user-images.githubusercontent.com/78883867/229385303-8e795233-d100-4f2f-ae14-2d6183c4be55.png' />


* Aguarde e clique em `Fechar`
<img width='500px' src='https://user-images.githubusercontent.com/78883867/229385338-1703252b-11a3-4e9f-ae5d-daf2920c82ab.png' />


* Agora no gerenciador de dispositivos a mensagem deveria mudar, mostrando a porta COM em que a impressora está conectada
![image](https://user-images.githubusercontent.com/78883867/229385364-cce71448-b0aa-452f-b874-a2c08e0e488f.png)



## Teste da Impressora com Porta COM

* Abra o `Elgin Utility` que pode ser baixado [aqui, ELGINUtilitySetup](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin/i9/Utilit%C3%A1rios)
* Clique em `Adicionar Impressora`

![image](https://user-images.githubusercontent.com/78883867/229385854-623ad4d3-a40a-4f4f-bc88-d50ac4791d3e.png)

* Selecione a Impressora e a porta COM que aparece no gerenciador de dispositivos e clique em `OK`

![image](https://user-images.githubusercontent.com/78883867/229385924-391650a9-2a74-4f9d-9f40-cd12743f41a7.png)

* Clique em `Teste de conexão`

![image](https://user-images.githubusercontent.com/78883867/229385945-c1db5796-3278-4807-92b0-7aae7e2f534b.png)

* Se aparecer uma message box com a mensagem "Conexão bem sucedida", parabéns, você atualizou o seu windows profilic com sucesso.

![image](https://user-images.githubusercontent.com/78883867/229385958-c6bd6bed-b212-4492-a0d7-27c3c944400b.png)

**Atenção! Caso não consiga localizar a impressora pelo utility, utilizando o driver prolific, refaça o procedimento anterior, mas dessa vez selecionando o driver nativo da Microsoft chamado DISPOSITIVO SERIAL USB**

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/548dbed3-0471-4481-a6df-694d32813d58)

Com a mudança, a impressora irá subir com esse nome em portas COM, aí só acessar novamente pelo utility e tentar trocar para comunicação USB

![image](https://github.com/ElginDeveloperCommunity/Impressoras/assets/19579349/85acaa8e-0de2-4125-8115-de0d8b581ef4)

## Mudar Impressora para Porta USB

* Execute o [Elgin Utility](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin/i9/Utilit%C3%A1rios)

* Selecione a Impressora como Porta COM

![image](https://user-images.githubusercontent.com/78883867/229386000-a683038d-26b0-4c99-92a1-df6582da0139.png)

* Selecione o botão `Configurações avançadas`

![image](https://user-images.githubusercontent.com/78883867/229386024-060ebdbb-c142-437e-9824-975ce1aa3027.png)

* Uma nova janela será aberta, agora selecione `Configurações Porta USB`

![image](https://user-images.githubusercontent.com/78883867/229386055-39dff193-4625-4df8-ae1a-c9030a90cefd.png)

* Outra janela será aberta, selecione a opção `USB` e clique em `Configurações`

![image](https://user-images.githubusercontent.com/78883867/229386068-0145a3e0-fa1d-40d4-899c-a52f6d626563.png)

* Você irá ouvir um beep da impressora e uma message box dirá `Configurado com sucesso. Reinicie a impressora`
![image](https://user-images.githubusercontent.com/78883867/229386078-f165b8c4-d88e-47f9-accf-effdadad9e4f.png)

* Desligue e ligue a impressora para que ela seja reiniciada
* Observando no Gerenciador de Dispositivos, você irá perceber que a impressora estará na a aba `Controlador USB (barramento serial universal)`

![image](https://user-images.githubusercontent.com/78883867/229386091-e006327e-f70d-4823-b3bb-f73799dd8b26.png)


## Teste da Impressora por Spooler
* Acesse o `Painel de Controle`
* Em `Hardware e Sons` selecione `Exibir impressoras e dispositivos`
![image](https://user-images.githubusercontent.com/78883867/229386102-5bad556f-00e4-4dbb-af47-dc422c213249.png)

* Selecione `Impressoras e Scanners`

![image](https://user-images.githubusercontent.com/78883867/229386119-be51e355-14cb-45a5-8b6a-a15343339ab5.png)

* A sua impressora já deve aparecer nas opções, selecione a impressora

![image](https://user-images.githubusercontent.com/78883867/229386137-a025ce18-4fd1-498e-90ae-da92d6b043f2.png)

* Clique em `Imprimir página de teste`

![image](https://user-images.githubusercontent.com/78883867/229386155-82e18a71-87d3-4618-8279-baddeccbb88d.png)


# Um pouco de História e um Alerta
A impressora fiscal nasceu em nosso país com a porta serial sendo o principal meio de comunicação entre ela e o computador (RS232) porta serial foi por anos e anos o principal meio. Hoje já não é mais! Aliás há muitos anos já não é mais. Apenas para conhecimento, existem dois tipos de porta serial DB9 e DB25, pelo nome você entende o número de pinos que a porta possui. Claramente a DB9 se tornou a mais popular com as impressoras fiscais. Em 1997-1998 quando programei pela primeira vez a MP2032 e a MP20Fi (Antes da Bemafi32) as portas das impressoras eram DB9.

Mas o tempo passou, veio a impressora térmica de cupom com MFD (ECF Térmico) e aí a necessidade de não mais usar a porta serial, mas sim a porta USB. E agora? Mais de 800.000 impressoras fiscais vendidas, de qualquer marca, todas com RS233, os sistemas de automação preparados e se comunicando pela RS232, DLLs preparadas para o protocolo serial RS232....tudo ficaria incompatível. E aí começou a ser vendido os conversores seriais/USB.  Foi a salvação! Agora poderíamos usar o cabo USB e não precisava mexer em nada no sistema que falava com o legado, a porta serial!! \o/ foi sensacional!

Com o tempo estes conversores começaram a ser embarcados na impressora fiscal e por isso não havia a necessidade de conversão externa, a impressora fiscal você plugava um cabo USB nela em uma ponta... e na outra ponta na USB do computador (até porque estava cada vez mais difícil achar computador com porta serial DB9) e aí a mágica acontecia!!! 

No windows, no gerenciador de dispositivos, aparecia uma porta serial!! Geralmente assim "Porta USB COM (COM4)" lembram disso? Isso quando não era "louco" e colocava "COM14" ou "COM17" 😬

Bem, mas a questão é que a conversão estava marcada nas impressoras. O nome disso é VCOM (ou virtual porta com RS232).

O Chip que faz esta conversão, o mais conhecido mundialmente é o **Prolific**. O mais vendido, mais conhecido e mais usado nas impressoras, SATs, tudo que tem a intenção de converter uma porta USB para Serial com objetivo de manter sistemas legados.

Tudo isso se mantém até hoje, inclusive nas impressoras não fiscais, impressoras de NFCE! 🤯 O que não deveria, não precisaria, não deveria ser mais necessário, mas para manter compatibilidade com um parque ainda "legado" de sistemas, sistemas as vezes embarcados em microcontroladores, peças antigas etc... Os fabricantes ainda embarcam o Conversor RS232 (porta serial) para a porta USB, assim podem usar sistemas e drivers e DLLs e componentes legados que ainda precisam do protocolo serial (RS232) mas não possuem a porta física e por isso usam fisicamente o cano USB a porta USB, mas no final das contas, no final do processo, tudo é convertido para protocolo serial.

Em 2022 houve uma atualização de Windows que prejudicou o funcionamento do driver Prolific. - não fazemos ideia do que foi exatamente no detalhe, mas aconteceu. Lembram? Lançamos um procedimento que corrigiu imediatamente.

O mais importante!!! Pedimos a todos que não fazem uso de legado (RS232) que configurassem as impressoras Elgin para trabalharem com UBS Nativa....e não mais com USB convertida! Assim futuros erros de conversão, e chip Prolific de conversão não mais aconteceriam. Porque?

**Porque quando vc configura uma impressora Elgin para trabalhar com USB nativa e não mais convertida, o chip prolific não é mais acionado e futuros erros de atualização não mais acontecerão**

Assim todos os parceiros que ano passado nos ligaram, falando que uma atualização de windows fez a conversão de USB <> Serial prolifc parar de funcionar, nós aplicamos a correção e *imediatamente* configuramos a impressora para ser USB nativa e não mais USB convertida prolifc. 

E BUM! 🤯 Nunca mais qualquer atualização de prolific traria problemas novamente. :) 😊

Na semana de final de março de 2023, houve uma nova atualização de Windows apresentando novamente um problema no driver prolific instalado. Quais foram as impressoras afetadas??? Todas aquelas que no ano passado não mudaram para a porta USB nativa, mas que apenas aplicaram a correção do ano passado e permaneceram com nossas impressoras i9 configuradas como USB Convertida Prolific. 😓

[Aqui neste vídeo](https://youtu.be/1FbZwpWeplo) está o procedimento de como corrigir.

Siga passo a passo o procedimento deste vídeo e novamente a impressora i9 que estiver configurada para USB Convertida (e não USB nativa) voltará a funcionar. ☺

### Alerta

Estamos em 2023. Se seu componente de comunicação ainda é RS232, fuja dele! Se sua DLL de comunicação ainda é RS232 fuja dela! Se aquele componente que te facilitou a vida inteira o desenvolvimento não evoluiu para porta USB nativa e ainda está usando o protocolo serial (rs232) saia dele. Mude já de componente. Estamos em 2023, e a porta USB traz mais segurança, funcionalidade e acima de tudo velocidade e sem problemas de atualização para manter legado.
