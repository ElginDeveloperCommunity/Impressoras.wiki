## Dicas para uso da família de impressoras Elgin (i7 plus, i8, i9 e MP-4200)  

Olá parceiro de software Elgin Bematech!


Você já homologou e usa alguma impressora da família de produtos mais confiáveis da automação brasileira?  
Quer ampliar o seu portfólio de ofertas para o seu cliente, mas **sem passar por todo o processo de homologação** e testes novamente? 

<u>Então esse doc é pra você.</u>  
<br></br>

Antes de mais nada, vale reforçar que **<u>todas as impressoras Elgin Bematech são totalmente compatíveis entre si</u>**, em qualquer modo de comunicação, seja comunicação direta, biblioteca ou spooler/CUPS. Ainda assim, para garantir que você tenha uma boa experiência no seu cliente e não precise percorrer todo o processo de homologação de novo, vamos listar algumas dicas e boas práticas ao substituir um modelo de impressora Elgin Bematech por outro:
<br></br>

### Cenário 01: Você utiliza comunicação direta nos padrões ESC/POS:
* Apenas garanta que a versão de firmware da impressora (i7 plus, i8, i9 ou MP-4200) está atualizada. Apenas isso basta. Confira [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin) para impressoras Elgin e [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Bematech) para impressoras Bematech.

### Cenário 02: Você utiliza comunicação por serviço de impressão do sistema operacional (spooler ou CUPS):
* Garanta que a versão de firmware da impressora (i7 plus, i8, i9 ou MP-4200) está atualizada. Apenas isso basta. Confira [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin) para impressoras Elgin e [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Bematech) para impressoras Bematech.
* Garanta que a versão do serviço de impressão (spooler Windows ou CUPS Linux) está atualizada. Confira [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin) para impressoras Elgin e [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Bematech) para impressoras Bematech..

### Cenário 03: Você utiliza pela biblioteca E1_Impressora (Windows, Linux ou Android):
* Garanta que a versão de firmware da impressora (i7 plus, i8, i9 ou MP-4200) está atualizada. Apenas isso basta. Confira [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin) para impressoras Elgin e [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Bematech) para impressoras Bematech.
* Garanta que a versão da biblioteca de comunicação E1 (Windows, Linux ou Android) está atualizada. Confira [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Elgin) para impressoras Elgin e [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Bematech) para impressoras Bematech..
  - **Importante**: Desde a versão de biblioteca E1_Impressora 01.06, não é mais mandatório alterar o modelo da impressora na função `AbreConexaoImpressora()`. O código do seu PDV pode permanecer inalterado, pois implementamos uma função de busca que, caso não consiga localizar o modelo informado anteriormente na função, procurará outra impressora Elgin (i7 Plus,i8 ou i9) compatível. 
  
<br></br>
<br></br>

Caso tenha qualquer problema nessas implantações mesmo após ter validado esses itens, mande uma mensagem para [Richard Spanhol](https://wa.me/+5511987622112), [Thais Santos](https://wa.me/+5511986734693) ou [Marlon Muniz](https://wa.me/+5541996727740) e vamos te ajudar no que precisar.
<br></br>

Abraço e até a próxima!  
Elgin Developers Community