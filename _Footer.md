Diagrama de Classe de Domínio


![image](https://user-images.githubusercontent.com/111537197/202038150-34ad6634-ae17-48f9-8fdc-e3be91ee8f82.png)
















   Dicionário – identidade conceitual das classes
   

Aula

•    A classe aula, representa a aula comprada pelo cliente com seguintes atributos: Matéria, Duração e Valor.

Matéria: Matéria de interesse do aluno.
Duração: Tempo em minutos referente a aula
Valor: Valor designado a aula

Professor
 
•    A classe professor, representa a entrada dos professores no aplicativo com os seguintes atributos: Nome, Matéria Lecionada, Informações Curriculares, CPF, E-mail, Senha.

Nome: Nome do professor
Matéria Lecionada: Matérias de conhecimentos do professor
Informações Curriculares: Informações sobre seu desenvolvimento profissional
CPF: Código de pessoa física
E-mail: E-mail para cadastro
Senha: Senha feito para o cadastro

Aluno

•    A classe aluno, representa a entrada dos alunos no aplicativo, com os seguintes atributos: Nome, Idade, E-mail, Senha
Nome: Nome do aluno.

Idade: Idade do aluno
E-mail: E-mail do cadastro
Senha: Senha do cadastro

Pagamento

•    A classe pagamento, representa as formas e meios de pagamento com os seguintes atributos: Nome pagador, Número do Cartão, Data de Vencimento do Cartão, CVV, CPF, Valor Pagamento.


Nome Pagador: Nome do pagante
Número do Cartão: Informações para o pagamento
Data de Vencimento do Cartão: Informações para o pagamento
CVV: Informações para o pagamento
CPF: Código de pessoa física
Valor Pagamento: Valor da compra

Pedido

•    A classe pedido, representa a junção das informações do processo, assim armazenando o aluno, o professor, o valor, e as informações detalhadas da aula, com os seguintes atributos: Cliente, Professor, Valor, Informações da aula.

Cliente: Informações do cliente sobre o pedido
Professor: Informações do professor que irá realizar o trabalho
Valor: Valor calculado para a aula
Informações da Aula: Informações contendo material utilizado para a utilização da aula.