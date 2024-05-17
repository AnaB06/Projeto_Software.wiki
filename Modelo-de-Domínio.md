
![MODELO DE DOMÍNIO (1)](https://github.com/AnaB06/Projeto_Software/assets/162132631/03efcab7-3ec8-4af9-9c56-d4816d41ca38)


<table> 
<tr> <td> <b>CLASSE</b> </td>  <td> <b>DESCRIÇÃO</b> </td> </tr>

<tr> <td> Empresa</b> </td>  <td> A classe Empresa é responsável por armazenar o nome, endereço, telefone, email e produtos disponíveis para aluguel de cada empresa cadastrada. A Empresa pode avaliar o Cliente; a Empresa possui Conta. </td> </tr>
<tr> <td> Cliente </td>  <td> A classe Cliente é responsável por armazenar o nome, a data de nascimento, o CPF, o endereço, o telefone e o email de cada cliente cadastrado. O Cliente possui Conta; o Cliente pode avaliar a Empresa e/ou a Instituição; o Cliente realiza Aluguel; o Cliente realiza Doação. </td> </tr>
<tr> <td> Instituição </td>  <td> A classe Instituição é responsável por armazenar o nome, endereço, telefone e email de cada instituição cadastrada. A Instituição possui Conta; a Instituição pode avaliar o Cliente. </td> </tr>
<tr> <td> Conta </td>  <td> A classe Conta é responsável por armazenar os dados de entrada da conta do Cliente, da Empresa e da Instituição, contendo o email e a senha. A Conta possui Cliente; a Conta possui Empresa; a Conta possui Instituição. </td> </tr>
<tr> <td> Avaliação </td>  <td> A classe Avaliação é responsável por armazenar as avaliações feitas pelo Cliente, pela Empresa e pela Instituição, contendo a nota e o comentário. A Avaliação pode ser realizada pelo Cliente; a Avaliação pode ser realizada pela Empresa; a Avaliação pode ser realizada pela Instiuição. </td> </tr>
<tr> <td> Aluguel </td>  <td> A classe Aluguel é responsável por armazenar os dados do pedido de aluguel feito pelo Cliente para a Empresa, contendo o nome da empresa que fornece o produto, a especificação do produto, o pagamento e o recebimento do produto. Um ou mais Aluguéis podem ser realizados pelo Cliente; o Aluguel é concluído por um Pagamento; um Aluguel é entregue através da forma de Recebimento. </td> </tr>
<tr> <td> Pagamento </td>  <td> A classe Pagamento é responsável por armazenar a forma de pagamento do pedido de Aluguel. Um ou mais Pagamentos são realizados por um Cliente; um Aluguel é concluído através de um Pagamento. </td> </tr>
<tr> <td> Doação </td>  <td> A classe Doação é responsável por armazenar a instituição que receberá a doação, as especificações do produto a ser doado e o recebimento do produto. Uma ou mais Doações são realizadas por um Cliente; uma Doação é entregue através da forma de Recebimento. </td> </tr>
<tr> <td> Recebimento </td>  <td> A classe Recebimento é responsável por armazenar a localização e o status do produto a ser recebido. Um Recebimento é entregue a partir de um pedido de Aluguel; um Recebimento é entregue a partir de um pedido de Doação.</td> </tr>

</table>