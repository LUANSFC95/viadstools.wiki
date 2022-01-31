Welcome to the viadstools wiki!

# Padrão de código (Python)

#### 1.1 Ponto e vírgula

Não termine suas linhas com ponto e vírgula, e não use ponto e vírgula para colocar duas condições na mesma linha.

#### 1.2 O comprimento de uma linha deve ter no máximo 80 caracteres.

Exceções para o limite de 80 caracteres:

- Longos _imports_
- _URLSs_ e _paths_

Não use barra invertida para continuação de linha, exceto para condições com _with_ que requerem três ou mais gerenciadores de contexto.

Faça uso da [junção implícita dentro de parênteses, chaves e colchetes](https://docs.python.org/3/reference/lexical_analysis.html#implicit-line-joining) do Python. Se necessário, você pode adicionar um par extra de parênteses em torno da expressão.

     Sim: foo_bar(self, width, height, color='black', design=None, x='foo',
                 emphasis=None, highlight=0)

          if (width == 0 and height == 0 and
              color == 'red' and emphasis == 'strong'):    

Quando uma string literal não couber em uma única linha, use parênteses para junção implícita.

     x = ('Isto vai criar uma string muito '
          'muito muito muito muito muito muito longa')

Dentro de comentários, coloque longas _URLs_ em suas próprias linhas se necessário.

     Sim:  # Veja detalhes em
           # http://www.example.com/us/developer/documentation/api/content/v2.0/csv_file_name_extension_full_specification.html

     Não:  # Veja detalhes em
          # http://www.example.com/us/developer/documentation/api/content/\
          # v2.0/csv_file_name_extension_full_specification.html

É permitido usar continuação por barras invertidas quando definimos uma condição com _with_ cuja expressão abrange três ou mais linhas. Para expressões com duas linhas, use um _with_ aninhado:

     Sim:  with very_long_first_expression_function() as spam, \
                very_long_second_expression_function() as beans, \
                third_thing() as eggs:
               place_order(eggs, beans, spam, beans) 

     Não:  with VeryLongFirstExpressionFunction() as spam, \
               VeryLongSecondExpressionFunction() as beans:
            PlaceOrder(beans, spam)

     Sim:  with very_long_first_expression_function() as spam:
               with very_long_second_expression_function() as beans:
                   place_order(beans, spam)































