Nesta etapa do projeto foi realizada a implementação de um diagrama de classes de domínio, com base nas implementações anteriores

As classes utilizadas foram as essenciais para o funcionamento do sistema, as quais foram decididas após tirarmos as classes irrelevantes ou redundantes dentre todas as possíveis classes

Para a etapa definimos este protótipo como sendo o mais correto: [Clique aqui](https://imgur.com/PHhNCoe)

Também elaboramos um pequeno dicionário explicando algumas classes, considerando a classe Solicitação como sendo a principal

- Cliente: 
       Esta classe contém todos os dados necessários para aqueles que desejam se cadastrar na plataforma para utiliza-la não sendo técnico. Há 4 atributos nela sendo eles: Nome do tipo string, RG do tipo int, CPF do tipo int e E-mail do tipo string.

- Aplicativo: 
       A principal função desta classe é saber de qual lugar virá o técnico e também tem a função de rastrear o técnico para informar o usuário, ambos os atributos são do tipo Boolean

- Endereço:
       Esta classe possui todas informações necessárias para saber onde o técnico está. Existem 3 atributos nela: Rua do tipo string, número do tipo int e complemento do tipo string.

- Serviço:
       A classe possui apenas 2 atributos sendo eles Problema do tipo String e Aparelho do tipo String

- Currículo:
       Esta classe tem como objetivo informar a qualidade profissional do técnico por meio de 3 atributos: Faculdade do tipo String, Curso do tipo String, Descrição do tipo String e está diretamente atribuída ao técnico

- Antecedentes:
        A função desta classe é verificar se há algum antecedente criminal no nome do técnico por 3 atributos: Descrição do tipo String, Processo do tipo String, Situação do tipo String que também está diretamente atribuída ao técnico

- Técnico:
       Esta classe possui todos os dados necessários para a realização de cadastro de técnicos pelo aplicativo, ela possui 10 atributos sendo eles endereço que é array list de endereço, Nome do tipo String, RG do tipo int, CPF do tipo int, E-mail do tipo String, Idade do tipo int, Profissão do tipo String, Especialidade do tipo String, Curriculo que é um array list de curriculo e Antecedentes que também é um array list de antecedentes

- Solicitação:
       Essa classe é a principal do diagrama, nela estão todas as especificações da requisição de serviço feita pelo cliente: Cliente do tipo String, Técnico do tipo String, Serviço que é um array list de serviço, Preço do tipo Double, Recibo do tipo int e formaPagamento do tipo String