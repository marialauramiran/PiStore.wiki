#### Caso de uso: Realizar reembolso

### Fluxo Principal
1. Cliente vai para página na qual pode visualizar seus jogos comprados.
2. Cliente seleciona qual jogo deseja reembolsar.
3. Sistema confirma se os requisitos para o reembolso foram atingidos.
4. Sistema envia confirmação secundaria por e-mail ao cliente.
5. Cliente insere o código de confirmação secundaria e confirma o pedido de reembolso.
6. Sistema realiza o processo de reembolso ao cliente.


### Fluxo Alternativos

1. O cliente não fez login.

     1.	O sistema informa que é necessário fazer login.
     2.	O sistema redireciona o cliente a página de login.
     3.	O cliente insere seus dados.
     4.	O sistema valida o login.
     5.	Retorna ao fluxo principal.

2. O cliente não possui nenhum jogo.

     1.	O sistema informa que não há reembolso disponível.
     2.	O sistema mostra uma opção para redirecionar o cliente a loja.

3. O pedido não atinge os requisitos para o reembolso.

     1.	O sistema avisa ao usuário que o reembolso não pode ser efetivado nesse produto.
     2. Retorna ao fluxo principal.

4. O cliente não aceitou a confirmação por e-mail.
  
     1.	O sistema avisa ao usuário que a solicitação foi cancelada.
     2.	Retorna ao fluxo principal.



|Retirar anúncio|Pré e Pós condições|
|-------------|-------|
|Pré-Condições|	O cliente possui algum jogo elegível ao reembolso.|
|Pós-Condições| O sistema retira o jogo da conta do cliente e seu dinheiro é reembolsado. | 
        

### Informações específicas


* Atores: Comprador
* Nome: Realizar reembolso
* Descrição: Caso de uso utilizado por clientes que possuam jogos elegíveis ao reembolso e desejam conseguir seu dinheiro de volta.
* Regras de negócio envolvidas: O reembolso de jogos fora da nossa plataforma só poderão ser feitos se o produto não for ativado e se estiver dentro do prazo de 1 dia e se o usuário jogou o jogo por menos de uma hora.


![](https://i.imgur.com/0JVAfzA.png)