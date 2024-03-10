# Solicitação de Serviços
### **1 – CLIENTE**

### **Realizar cadastro:**

* Entrada: Adiciona seus dados pessoais;

* Saída: Cadastro foi salvo e escolhe entre doar ou alugar algum item.

### **Doar:**

* Entrada: Pesquisar nas proximidades os centros de doações;

* Saída: Selecionar como deseja realizar a doação.

### **Pesquisar local do centro de doações:**

* Entrada: Escolher entre ir ao estabelecimento levar a doação ou esperar uma ir retirar:

* Saída: Agendamento da data.

### **Alugar:**

* Entrada: Especifica o tipo de produto;

* Saída: Média de preço.

### **Solicita média de preço:**

* Entrada: Solicita orçamento para determinado aluguel:

* Saída: Aguarda a resposta da empresa.

### **Agendamento:**

* Entrada: Confirma se há alterações nos pedidos ou cancelamento;

* Saída caso não houver solicitação de alteração ou cancelamento: realiza o pagamento (em caso de aluguel) ou confirma a doação;

* Saída caso haja solicitação para alterar: o cliente deve especificar as alterações e o software informará a empresa;

* Saída caso haja solicitação para cancelar: o pedido será terminado.

### **Pagamento:**

* Entrada: Cliente realiza o pagamento do aluguel;

* Saída: Processo encerrado.

### **2 – SOFTWARE (ShareItUp):**

### **Salva cadastro:**

* Entrada 1: Dados cadastro do usuário;

* Entrada 2: Dados do cadastro da empresa/instituição;

* Saída 1: Envia os dados dos cadastros para o banco de dados.

### **Armazena solicitações de aluguel:**

* Entrada 1: Solicitação de aluguel do cliente;

* Entrada 2: Pedido de verificação feito pela empresa sobre solicitações de aluguel;

* Entrada 3: Dados de cadastro do cliente/empresa/instituição.

### **Fornece o endereço da empresa/cliente conforme solicitado:**

* Entrada 1: Dados de cadastro do cliente/empresa/instituição;

* Saída 1: Fornece o endereço do estabelecimento mais próximo do cliente;

* Saída 2: Fornece o endereço do cliente para a instituição;

* Saída 3: Processo encerrado.

### **Alterar:**

* Entrada 1: Pedido de alterar a solicitação;

* Entrada2: Alterações solicitadas pelo cliente;

* Saída1: Retorna para a opção de alterar o pedido:

### **Cancelar:**

* Entrada: Pedido de cancelar a solicitação;

* Saída: Solicitação cancelada.

### **3 – PARCEIROS:**

### **Realizar cadastro;**

* Entrada: Registra-se como empresa (aluguel) ou instituição (doação);

* Saída: Cadastro foi salvo.

### **Adiciona Catálogo (empresa):**

* Entrada: Transcreve o catálogo para o site;

* Saída: Catálogo salvo no perfil da empresa.

### **Verifica solicitações de aluguel:** 

* Entrada: Checa as notificações e verifica se há solicitações de aluguel;

* Saída caso hajam solicitações: retorna as informações com a média de preço ao cliente;

* Saída caso não haja solicitação: processo encerrado.

### **Retorna informação para o cliente:** 

* Entrada: Retorna o orçamento para o cliente de acordo com a peça escolhida;

* Saída: Aguarda confirmação de pagamento pelo cliente caso não haja cancelamento.

### **Entrega do produto:**

* Entrada: Entrega para o cliente o aluguel a ser feito;

* Saída: Processo encerrado.

### **Verificar retirada de doações (instituição):**

* Entrada: Verifica o modo de retirada de doações;

* Saída 1: No caso de retirada no endereço do cliente, o software fornece os dados necessários;

* Saída 2: Aguarda o cliente no estabelecimento.

### **Equipe retira no endereço do cliente:**

* Entrada: Equipe vai até o endereço do cliente retirar as doações;

* Saída: Doação realizada.

### **Aguarda o cliente levar o(s) item(s) até o estabelecimento:**

* Entrada: Aguardar até o cliente chegar com as doações;

* Saída: Doação realizada.

# Processo de Entrega/Retirada 

### **1 – CLIENTE:**

* Em caso de doação, o cliente aguarda a retirada do item pela empresa ou leva o item até o estabelecimento;

* Aguarda a avaliação do item feita pela empresa;

* Caso a doação esteja condizente com o que o cliente relatou, a doação é concluída;

* Caso contrário, a doação é cancelada.

* Em caso de aluguel, após o recebimento do produto, o cliente verifica sua qualidade;

* Caso não hajam defeitos, o aluguel é concluído;

* Caso contrário, o usuário deve comunicar a empresa e retornar o produto.

### **2 – SOFTWARE (ShareItUp):**

* Fornece o endereço do usuário/empresa caso necessário;

* Em caso de doação, confirma os dados enviados pelo usuário relatando o estado de conservação do item;

* Em caso de aluguel, fornece o endereço do cliente caso o produto seja enviado por uma empresa privada ou pelos correios.

### **3 – PARCEIROS:**

### **Empresa (aluguel):**

* Separa o produto que o cliente desejou;

* Caso o cliente venha retirar no estabelecimento, a empresa o aguarda;

* Caso contrário, a empresa verifica o tamanho e distância da entrega;

* Se o produto consegue ser enviado pelos correios, a empresa preenche um formulário de envio;

* Se o produto for enviado através de uma empresa privada, a empresa preenche um formulário e envia para a transportadora. 

### **Instituição (doação):**

* Caso o cliente vá até a instituição realizar a doação, aguardar a chegada do cliente;

* Caso contrário, a instituição recebe o endereço do usuário e se dirige ao local;

* Verifica o estado de conservação do item de acordo com o que foi relatado pelo cliente;

* Em caso de discrepância, a doação é cancelada e o item é retornado ao usuário;

* Caso contrário, a doação é realizada.

# **DEVOLUÇÃO DO PRODUTO (ALUGUEL):**
### **1 – CLIENTE:**

* Comunica a empresa sobre a devolução do produto;

* Gera documento para a devolução;

* Caso o usuário queira enviar o produto pelos correios/transportadora, aguarda a chegada do produto na loja;

* Caso contrário, usuário se dirige até o estabelecimento.

### **2 – SOFTWARE (ShareItUp):**

* Fornece o endereço da empresa para o cliente.

### **3 – EMPRESA:**

* Confirma a chegada do produto. 











