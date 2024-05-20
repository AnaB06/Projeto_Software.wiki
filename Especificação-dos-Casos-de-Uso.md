# UC-01 Realizar Cadastro 

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC – 01 Realizar cadastro </td>
</tr>

<tr>
<td><b>Função</b></td> <td>Permitir que um novo usuário crie uma conta no sistema fornecendo as informações necessárias</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>O usuário deve ter acesso ao sistema e estar na página de cadastro</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>Uma nova conta de usuário é criada e armazenada no sistema</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
1 – O usuário acessa a página de cadastro;<br/>
2 – O sistema exibe o formulário de cadastro;<br/>
3 – O usuário preenche os campos obrigatórios (nome, email, senha, etc.);<br/>
4 – O usuário clica no botão "Cadastrar";<br/>
5 – O sistema valida as informações inseridas;<br/>
6 – O sistema cria uma nova conta de usuário no banco de dados;<br/>
7 – O sistema exibe uma mensagem de sucesso e redireciona o usuário para a página de doação e aluguel.
</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td>
1 – O cliente deixa um campo obrigatório vazio;<br/>
2 – O sistema exibe uma mensagem de erro solicitando o preenchimento de todos os campos obrigatórios.
</td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>Falha no envio do email de confirmação</td>
</tr>


</table>





# UC-02 Realizar Login

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC – 02 Realizar login </td>
</tr>

<tr>
<td><b>Função</b></td> <td>Permitir que um usuário existente acesse sua conta no sistema inserindo seus dados de login</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>O usuário deve ter uma conta previamente cadastrada no sistema</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O usuário é autenticado e tem acesso à sua conta e às funcionalidades permitidas para usuários logados</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
1 – O usuário acessa a página de login;<br/>
2 – O sistema exibe o formulário de login;<br/>
3 – O usuário preenche os campos obrigatórios (email e senha);<br/>
4 – O usuário clica no botão "Entrar";<br/>
5 – O sistema valida as credenciais inseridas;<br/>
6 – As credenciais são validadas, e o sistema autentica o usuário;<br/>
7 – O sistema redireciona o usuário para a página inicial do perfil do usuário logado.
</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td>
1 – O sistema detecta que a senha está incorreta;<br/>
2 – O sistema exibe uma mensagem de erro informando o usuário que a senha está incorreta.
</td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>Falha na conexão do banco de dados do sistema</td>
</tr>


</table>





# UC-03 Alterar Dados do Perfil

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC – 03 Alterar dados do perfil</td>
</tr>

<tr>
<td><b>Função</b></td> <td>Permitir que o usuário altere as informações relacionadas ao seu login, como nome, email, senha, endereço, etc</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>O usuário deve estar cadastrado no sistema</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>As informações de login do usuário são atualizadas no sistema</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
1 – O usuário acessa as configurações da sua conta;<br/>
2 – O usuário seleciona a opção para alterar os dados de login;<br/>
3 – O sistema exibe o formulário de alteração de dados de login;<br/>
4 – O usuário atualiza os campos desejados;<br/>
5 – O usuário salva as alterações feitas;<br/>
6 – O sistema valida as novas informações inseridas;<br/>
7 – As informações são validadas, e o sistema atualiza os dados de login do usuário;<br/>
8 – O sistema exibe uma mensagem de sucesso informando que as alterações foram salvas com êxito.
</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td>    </td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>Falha no sistema ao salvar as alterações</td>
</tr>


</table>




# UC-04 Solicitar Aluguel

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC – 04 Solicitar aluguel</td>
</tr>

<tr>
<td><b>Função</b></td> <td>Solicitação para alugar peças de roupa</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>Estar logado no sistema</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>Mudança de tela para o menu de navegação</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
O cliente solicita o aluguel:<br/>
1– O cliente solicita o aluguel;<br/>
2– O Sistema apresenta o menu com as opções de aluguel;<br/>
3 – O cliente escolhe o que deseja alugar;<br/>
4 – O Sistema apresenta as opções de agendamento para a retirada do produto ou alterações no pedido de aluguel;<br/>
5 – O cliente escolhe o dia e o horário disponível para a retirada;<br/>
6 – O Sistema valida os dados e confirma o pedido de aluguel.

</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td>
O cliente solicita o aluguel, mas deseja alterar o pedido:
1 – O cliente solicita o aluguel;<br/>
2 –  O Sistema apresenta o menu com as opções de aluguel;<br/>
3 – O cliente escolhe o que deseja alugar;<br/>
4 - O Sistema apresenta as opções de agendamento para a retirada do produto ou alterações no pedido de aluguel;<br/>
5 – O cliente escolhe alterar o pedido;<br/>
6 – O sistema disponibiliza a alteração no pedido;<br/>
7 – O cliente altera o pedido;<br/> 
8 – O sistema confirma a alteração e apresenta opções de agendamento para a retirada do produto;<br/>
9 - O cliente escolhe o dia e o horário disponível para a retirada;<br/>
10 – O Sistema valida os dados e confirma o pedido de aluguel.
</td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>O cliente solicita o aluguel, mas não possui cadastro ainda</td>
</tr>


</table>





# UC-05 Navegar pelo Menu 

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC-05 Navegar pelo menu</td>
</tr>

<tr>
<td><b>Função</b></td> <td>Permitir que o usuário navegue pelas opções do menu de itens disponíveis para alugar</td>
</tr>

<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>O usuário deve estar logado em sua conta no sistema e deve ter escolhido a opção de realizar aluguel na tela inicial</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O usuário terá escolhido o(s) produto(s) que deseja alugar e será direcionado para a tela de realização de pagamento</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>

1 – O cliente visualiza o menu de itens disponíveis para aluguel na interface da empresa;<br/>
2 – O cliente navega pelos itens disponíveis e escolhe o que deseja alugar;<br/>
3 – O cliente seleciona o item desejado, adicionando-o à sacola de compras.
</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td></td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>Erro de carregamento da página de menu</td>
</tr>


</table>




# UC-06 Agendar Retirada do Produto 

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC-06 Agendar Retirada do Produto</td>
</tr>

<tr>
<td><b>Função</b></td> <td>Agendar uma data e horário para a retirada do produto em determinada loja</td>
</tr>

<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>Ter escolhido um item para alugar </td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O sistema disponibilizará a opção de alterar ou confirmar o pedido</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
O cliente escolhe um produto que deseja alugar:<br/>
1 – O cliente escolhe a opção de agendar a retirada do produto;<br/>
2 – O sistema oferece as datas livres para a retirada;<br/>
3 – O cliente escolhe a data desejada para retirar o aluguel da loja;<br/>
4 – O Sistema confirma o agendamento e exibea tela de pagamento;<br/>
5 – O cliente realiza o pagamento; <br/>
6 – O Sistema confirma o pagamento.
</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td></td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>O cliente não aparece para a retirada do produto e recebe uma notificação para reagendar a data</td>
</tr>


</table>




# UC-07 Solicitar Alterações nos Pedidos de Aluguel 

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC-07 Solicitar alterações no pedido de aluguel</td>
</tr>

<tr>
<td><b>Função</b></td> <td>Cliente solicita alterações em um pedido prévio</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td> O usuário deve possuir cadastro e ter realizado um pedido previamente</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O sistema identifica o pedido e solicita as alterações ao cliente</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
1 – O cliente identifica o pedido que pretende alterar;<br/>
2 – O sistema apresenta as informações do pedido;<br/>
3 – O cliente preenche as alterações que necessita.
</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td></td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>
1 – O usuário identifica o pedido que pretende alterar;<br/>
2 – Preenche as alterações que necessita;<br/>
3 – Caso não seja possível realizar a alteração, a solicitação é cancelada e o cliente é notificado.
</td>
</tr>


</table>




# UC-08 Confirmar Pedido 

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC-08 Confirmar pedido</td>
</tr>

<tr>
<td><b>Função</b></td> <td>Permitir que o cliente confirme o(s) item(s) selecionado(s) no carrinho de compras antes de efetuar o pagamento</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td> O cliente deve estar autenticado no sistema e possuir um ou mais itens adicionados ao carrinho de compras</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O pedido é confirmado e o cliente é redirecionado para a página de pagamento</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>

1 – O cliente revisa os itens selecionados no carrinho de compras;<br/>
2 – O cliente confirma os itens selecionados clicando no botão "Confirmar Pedido";<br/>
3 – O sistema registra o pedido e exibe uma mensagem de confirmação.

</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td></td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>
Carrinho de compras vazio:
1 – O cliente tenta confirmar o pedido;<br/>
2 – O sistema verifica que o carrinho de compras está vazio;<br/>
3 – O sistema exibe uma mensagem de erro ao cliente: "Seu carrinho de compras está vazio. Adicione itens antes de confirmar o pedido."

</td>
</tr>


</table>




# UC-09 Cancelar Pedido 

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC-09 Cancelar pedido</td>
</tr>

<tr>
<td><b>Função</b></td> <td>Permitir que o cliente cancele um pedido que ele já confirmou anteriormente</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td> O cliente deve ter um pedido confirmado no sistema</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O pedido é cancelado e o item é removido do sistema de pedidos</td>
</tr>

<tr>
<tr>
<td><b>Fluxo Principal</b></td> <td>

1 – O cliente acessa a página de pedidos na interface do aplicativo;<br/>
2 – O cliente seleciona o pedido que deseja cancelar;<br/>
3 – O cliente solicita o cancelamento do pedido clicando no botão "Cancelar Pedido";<br/>
4 – O sistema confirma o cancelamento do pedido e remove os itens do pedido.
</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td></td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>
Pedido não Encontrado:
1 – O cliente tenta cancelar um pedido;<br/>
2 – O pedido não é encontrado no sistema;<br/>
3 – O sistema exibe uma mensagem de erro ao cliente: "Pedido não encontrado. Verifique os detalhes do pedido e tente novamente."
</td>
</tr>


</table>



# UC-10 Realizar Pagamento 

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC – 10 Realizar Pagamento</td>
</tr>

<tr>
<td><b>Função</b></td> <td>Realizar o pagamento referente aos itens de aluguel</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente, Empresa</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>Ter confirmado o pedido de aluguel</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O sistema disponibilizará a realização de avaliações</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
O cliente deseja pagar pelos itens de aluguel:<br/>
1 – O sistema disponibiliza o formulário perguntando qual o método de pagamento;<br/>
2 - O cliente escolhe o método de pagamento e insere as informações necessárias;<br/>
3 – O Sistema processa o pagamento e retorna com a notificação ao cliente e á empresa;<br/>
4 – A empresa confirma, separa o pedido e aguarda até a retirada do cliente.

</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td></td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>
Há danos ou atraso na devolução do aluguel:<br/>
1 - A empresa avaliará a gravidade da situação e disponibilizará o valor da multa a ser acertada;<br/>
2 – O cliente confere a multa e realiza o pagamento;<br/>
3 – A empresa confirma o pagamento e a devolução do aluguel.
</td>
</tr>

</table>




# UC-11 Solicitar Doação 

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC-11 Solicitar Doação</td>
</tr>

<tr>
<td><b>Função</b></td> <td>Cliente requisita uma doação</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>O cliente deve estar cadastrado para possuir acesso a esta função</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O sistema disponibiliza a opção de doação</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
1 – O cliente solicita doação;<br/>
2 – O sistema disponibiliza formulário de doação;<br/>
3 – O cliente preenche os dados solicitados como condições, especificações e tipo de item.

</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td></td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>Usuário cancela a solicitação e volta ao menu</td>
</tr>


</table>




# UC-12 Escolher Método de Entrega do Item 

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC-12 – Escolher método de entrega do item</td>
</tr>

<tr>
<td><b>Função</b></td> <td> O usuário escolhe o método de entrega do item que deseja doar </td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>O cliente deve ter realizado a solicitação prévia de doação do item, com a solicitação aprovada e possuir cadastrado</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O sistema disponibiliza os métodos de entrega do item doado</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
O cliente deseja pagar pelos itens de aluguel:<br/>
1 – O usuário escolhe a forma que deseja entregar o item;<br/>
2 – Caso tenha escolhido que a instituição retire, selecionar o endereço, data e horário para retirada.

</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td></td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td> Usuário cancela a solicitação de doação </td>
</tr>


</table>





# UC-13 Registrar os Pontos de Fidelidade do Cliente 

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC-13 Registrar os pontos de fidelidade do cliente</td>
</tr>

<tr>
<td><b>Função</b></td> <td>A instituição registra os pontos de fidelidade do cliente </td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Instituição</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>
1 - Cliente ser cadastrado no sistema;<br/>
2 - Cliente realizar com sucesso pelo menos uma doação.
</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O cliente passa a possuir pontos de fidelidade registrados para serem utilizados como desconto na ação de realizar aluguel</td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
1 - A instituição verifica se o cliente já realizou doações pelo sistema;<br/>
2 - A instituição registra pontos de fidelidade para o cliente conforme as doações que ele realizou.


</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td>
1 - A instituição verifica que o cliente não realizou nenhuma doação pelo sistema;<br/>
2 - A instituição não registra os pontos de fidelidade.
 </td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>
1 - A instituição verifica que o cliente atingiu o limite de desconto;<br/>
2 - A instituição não registra os pontos de fidelidade.

</td>
</tr>


</table>




# UC-14 Utilizar Pontos de Fidelidade

<table> 

<tr>
<td><b>Identificação</b></td> <td><b>UC-14 Utilizar os pontos de fidelidade</td>
</tr>

<tr>
<td><b>Função</b></td> <td>Cliente obtém desconto com o uso dos pontos de fidelidade</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>
1 - Cliente ser cadastrado no sistema;<br/>
2 - Cliente ter realizado pelo menos uma doação;<br/>
3 - Cliente deseja realizar um aluguel.

</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>Desconto aplicado no valor final do aluguel que o cliente deseja realizar </td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
1 - O cliente seleciona o item que deseja alugar;<br/>
2 - O cliente verifica pelo sistema se a empresa que fornece o item aceita o uso dos pontos de fidelidade;<br/>
3 - O cliente aplica seus pontos de fidelidade acumulados;<br/>
4 - O cliente consegue desconto no valor final da compra.


</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td>
1 - O cliente escolhe não utilizar os pontos de fidelidade
 </td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>
A empresa que o cliente deseja realizar o aluguel não aceita que descontos sejam aplicados sobre a compra

</td>
</tr>


</table>





# UC-15 Realizar Avaliações  
<table>

<tr>
<td><b>Identificação</b></td> <td><b>UC-15 Realizar avaliações</td>
</tr>

<tr>
<td><b>Função</b></td> <td>O cliente, a empresa e/ou a instituição são avaliados e/ou realizam avaliações</td>
</tr>


<tr>
<td><b>Atores</b></td> <td>Cliente, Empresa, Instituição</td>
</tr>

<tr>
<td><b>Pré-Condição</b></td> <td>
1 - O cliente, a empresa e a instituição precisam estar cadastrados no sistema;<br/>
2 - É necessário que o cliente tenha realizado com sucesso pelo menos uma compra ou doação;<br/>
3 - É necessário que a empresa tenha vendido com sucesso pelo menos um aluguel do seu catálogo;<br/>
4 - É necessário que a instituição tenha recebido com sucesso pelo menos uma doação.


</td>
</tr>

<tr>
<td><b>Pós-Condição </b></td> <td>O cliente avalia a empresa no caso de aluguel, ou a instituição no caso de doação, assim como a empresa e/ou a instituição avaliam o cliente </td>
</tr>

<tr>
<td><b>Fluxo Principal</b></td> <td>
1 - O cliente verifica pelo sistema se ele já realizou avaliação para a empresa;<br/>
2 - O cliente avalia a empresa em que realizou o aluguel;<br/>
3 - A empresa avalia o cliente que pagou pelo aluguel;<br/>
4 - O cliente verifica pelo sistema se ele já realizou avaliação para a instituição;<br/>
5 - O cliente avalia a instituição que recebeu sua doação;<br/>
6 - A instituição avalia o cliente que realizou a doação.



</td>
</tr>

<tr>
<td><b>Fluxo Alternativo</b></td> <td>
1 - Um ou mais atores escolhem pular o processo de avaliação
 </td>
</tr>

<tr>
<td><b>Fluxo de Exceção</b></td> <td>
1 - O cliente confirma pelo sistema que ele já realizou avaliação para a empresa;<br/>
2 - O cliente pula o processo de avaliação;<br/>
3 - O cliente confirma pelo sistema que ele já realizou avaliação para a instituição;<br/>
4 - O cliente pula o processo de avaliação.


</td>
</tr>


</table>

