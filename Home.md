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

     Yes: foo_bar(self, width, height, color='black', design=None, x='foo',
                 emphasis=None, highlight=0)

          if (width == 0 and height == 0 and
              color == 'red' and emphasis == 'strong'):    

Quando uma string literal não couber em uma única linha, use parênteses para junção implícita.

     x = ('This will build a very long long '
          'long long long long long long string')

Dentro de comentários, coloque longas _URLs_ em suas próprias linhas se necessário.

     Yes:  # See details at
           # http://www.example.com/us/developer/documentation/api/content/v2.0/csv_file_name_extension_full_specification.html























