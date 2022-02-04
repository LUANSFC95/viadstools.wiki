Welcome to the viadstools wiki!

# Padrão de código (Python)

Aqui temos uma proposta de estruturação de código seguindo o [estilo proposto pelo Google](https://google.github.io/styleguide/pyguide.html). Para auto-formatação de código de acordo com esta proposta, você pode usar o [yapf](https://github.com/google/yapf).

Para verificação de bugs e problemas com estilo de escrita de código, sugerimos a utilização do [Pylint](https://pylint.pycqa.org/en/latest/user_guide/run.html), com as configurações listadas neste [pylintrc](https://google.github.io/styleguide/pylintrc).

As descrições nas _docstrings_ devem ser feitas utilizando o idioma português. Nomes de variáveis, funções, métodos, classes... etc não têm restrições de idioma.

#### 1.1 Ponto e vírgula

Não termine suas linhas com ponto e vírgula, e não use ponto e vírgula para colocar duas condições na mesma linha.

#### 1.2 O comprimento de uma linha deve ter no máximo 80 caracteres.

Exceções para o limite de 80 caracteres:

- Longos _imports_
- _URLSs_ e _paths_

Não use barra invertida para continuação de linha, exceto para condições com `with` que requerem três ou mais gerenciadores de contexto.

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

É permitido usar continuação por barras invertidas quando definimos uma condição com `with` cuja expressão abrange três ou mais linhas. Para expressões com duas linhas, use um `with` aninhado:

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

### 1.3 Parênteses

Use parênteses moderadamente.

É válido, mas não uma regra, usar parênteses em volta de tuplas. Não use parênteses em declarações de `return` ou declarações de condições, ao menos que o uso seja para continuação implícita de linha ou para indicar uma tupla.

     Sim: if foo:
              bar()
          while x:
              x = bar()
          if x and y:
              bar()
          if not x:
              bar()
          # Para uma tupla de 1 item, os ()s são mais visualmente óbvios que a vírgula.
          onesie = (foo,)
          return foo
          return spam, beans
          return (spam, beans)
          for (x, y) in dict.items(): ...

     Não:  if (x):
              bar()
          if not(x):
              bar()
          return (foo)

### 1.4 Vírgulas à direita em sequências de itens?

Vírgulas à direita em sequências de itens são recomendadas somente quando `]`, `)` ou `}` são fechados em uma linha diferente à do elemento final.

     Yes:   golomb3 = [0, 1, 3]
     Yes:   golomb4 = [
                0,
                1,
                4,
                6,
             ]

     No:    golomb4 = [
                0,
                1,
                4,
                6
            ]

### 1.5 Linhas em branco

Duas linhas em branco após definições _top-level_ , sejam as definições funções ou classe. Uma linha em branco entre definições de métodos e entre a linha `class` e o primeiro método. Nenhuma linha em branco em seguida da linha `def`. Use linhas em branco conforme julgue necessário dentro de funções e métodos.

### 1.6 Espaços em branco

Siga as regras da tipografia padrão para o uso de espaços em branco em torno da pontuação.

Sem espaços em branco dentro de parênteses, chaves ou colchetes.

     Sim: spam(ham[1], {'eggs': 2}, [])

     Não:  spam( ham[ 1 ], { 'eggs': 2 }, [ ] )

Sem espaços em branco antes de vírgula, ponto e vírgula ou dois pontos. Use espaço em branco depois de vírgula, ponto e vírgula ou dois pontos, exceto no final de uma linha.

     Sim: if x == 4:
              print(x, y)
          x, y = y, x

     Não:  if x == 4 :
              print(x , y)
          x , y = y , x

Sem espaço em branco antes de abrir parêntese, chave ou colchete que inicia um argumento de `list`, `index`, `slice`.

     Sim: spam(1)

     Não:  spam (1)

     Sim: dict['key'] = list[index]

     Não:  dict ['key'] = list [index]

Sem espaço em branco à direita.

Envolva operadores binários com um único espaço em ambos os lados para `(=)`, comparações (`==, <, >, !=, <>, <=, >=, in, not in, is, is not`), e Booleanos (`and, or, not`). Use seu melhor julgamento para inserção de espaços em torno de operadores aritméticos (`+, -, *, /, //, %, **, @`).

     Sim: x == 1

     Não:  x<1

Nunca use espaços em `=` quando passar argumentos _keyword_ ou definir um valor de parâmetro _default_.

     Sim: def complex(real, imag=0.0): return Magic(r=real, i=imag)
     Sim: def complex(real, imag: float = 0.0): return Magic(r=real, i=imag)

     Não:  def complex(real, imag = 0.0): return Magic(r = real, i = imag)
     Não:  def complex(real, imag: float=0.0): return Magic(r = real, i = imag)

Não use espaços para alinhar tokens verticalmente (aplica-se a `:`, `#`, `=`, etc.):

     Sim:
       foo = 1000  # comentário
       long_name = 2  # comentário que não deveria estar alinhado

       dictionary = {
           'foo': 1,
           'long_name': 2,
       }

     Não:
       foo       = 1000  # comentário
       long_name = 2     # comentário que não deveria estar alinhado

       dictionary = {
           'foo'      : 1,
           'long_name': 2,
       }

### 1.7 Comentários e Docstrings

Tente utilizar as regras certas  para _docstrings_ de métodos, módulos, funções e comentários em linha.

### 1.8 Comentários e Docstrings

#### 1.8.1 Docstrings 

O Python utiliza _docstrings_ para documentar códigos. Uma _docstring_ é uma _string_ que é a primeira declaração em um pacote, módulo, classe ou função. Essas _strings_ podem ser extraídas automaticamente através do membro `__doc__` do objeto e são usadas pelo `pydoc`. Sempre use o formato de três aspas duplas `"""` para _docstrings_ (de acordo com [PEP 257](https://www.python.org/dev/peps/pep-0257/)). Uma _docstring_ deve ser organizada como uma linha de resumo (uma única linha não excedendo 80 caracteres) terminada por uma vírgula, ponto de interrogação ou exclamação. Quando houver necessidade de uma descrição maior (ideal), essa linha deve ser seguida por uma linha em branco, que é seguida pelo resto da _docstring_. começando no mesmo alinhamento da primeira aspa dupla da primeira linha. Abaixo mais algumas dicas de formatação de docstring.

#### 1.8.2 Módulos

Os arquivos devem começar com uma _docstring_ descrevendo o conteúdo e usabilidade do módulo em português.

     """Uma única linha resumo do módulo ou programa, terminando com um ponto final.

     Deixe uma linha em branco. O resto desta docstring deve conter uma descrição
     geral do módulo ou programa. Opcionalmente, pode conter uma breve descrição
     de classes e funções exportadas e/ou exemplos de usabilidade.

       Exemplo típico de uso:

       foo = ClassFoo()
       bar = foo.FunctionBar()
     """
 
#### 1.8.3 Funções e Métodos

Nesta seção, _função_ significa método, função ou geradores.

Uma função deve conter uma _docstring_, a não ser que atenda todos os seguintes critérios:

- não visível externamente
- muito curta 
- óbvia 

Uma _docstring_ deve dar informações suficientes para para escrevermos umas chamada à função sem precisar ler seu código. A _docstring_ deve descrever a sintaxe de chamada da função e sua semântica, mas não seus detalhes de implementação, a não ser que esses detalhes sejam relevantes para saber como a função é usada. 

A _docstring_ deve ser usada no estilo descritivo (`"""Conta o número de linhas de uma tabela"""`). A _docstring_ para um descritor de dado `@property` deve usar o mesmo estilo que a _docstring_ para um atributo ou argumento de uma função (`"""O caminho da tabela"""` ao invés de `"""Retorna o caminho da tabela"""`).

Um método que sobrescreve um método de uma classe base pode ter uma _docstring_ simples mandando o leitor para a _docstring_ do método sobrescrito, como por exemplo `"""Veja a classe base"""`. A ideia é que não há necessidade de repetir múltiplos valores de documentação que já estejam presentes na _docstring_ do método base. Entretanto, se o comportamento do método de sobrescrita é substancialmente diferente do método sobrescrito, ou detalhes precisam ser expostos (por exemplo, documentar efeitos colaterais), uma _docstring com pelo menos essas diferenças é necessária no método de sobrescrita. 

Certos aspectos de uma função devem ser documentados em seções especiais, listados abaixo. Cada seção começa com uma linha de título, a qual termina com dois pontos. Todas as outras seções devem manter uma identação de dois ou quatro espaços. Essas seções podem ser omitidas em casos onde o nome da função seja informativo o bastante tal que possa ser descrita com uma _doctring_ de uma linha.

#### Args
Liste cada parâmetro pelo nome. O nome do parâmetro deve ser seguido por uma descrição, que é separada por dois pontos, seguida de um espaço ou uma nova linha. Se a descrição for muito comprida para caber em uma única linha de 80 caracteres, use uma identação de 2 ou 4 espaços a mais que o alinhamento do nome do parâmetro. A descrição requer os tipos do parâmetro se o código não conter _type hint_. Para esta projeto, sugerimos a utilização de _type hint_.

#### Returns
Descreva o tipo e a semântica do valor retornado. Se a função retorna somente `None`, essa seção não é necessária. Também pode ser omitida se a _dcstring_ começa com a palavra _Retorna_, (por exemplo, `"""Retorna contagem de linhas de uma tabela"""`) e se a sentença inicial é suficiente para descrever o valor retornado. Não use o "estilo NumPy", que frequentemente documenta o retorno de uma tupla como se fosse um retorno de múltiplos valores com nomes individuais (sem mencionar a tupla). Ao invés disso, descreva o valor retornado como: "Retorna a tupla (mat_a, mat_b), onde mat_a é...., e mat_b é..."

#### Raises
Liste todas as exceções que são relevantes para a interface seguida por uma descrição. Use um nome de exceção similar + vírgula + espaço ou nova linha com estilo de identação descrito em *Args*.

     def fetch_smalltable_rows(table_handle: smalltable.Table,
                               keys: Sequence[Union[bytes, str]],
                               require_all_keys: bool = False,
     ) -> Mapping[bytes, Tuple[str, ...]]:
         """Busca linhas de uma SmallTable.

         Recupera as linhas pertencentes às chaves fornecidas da instância Table 
         representada por table_hand. Chaves string serão formatadas em UTF-8.

         Args:
             table_handle:
               Uma instância smalltable.Table instance aberta.
             keys: 
               Uma sequência de strings representando a chave de cada linha da tabela
               a ser recuperada. Chaves string serão formadatas em UTF-8.
             require_all_keys: 
               Se verdadeiro, apenas linhas com valores definidos para todas as chaves serão retornadas.

         Returns:
             Um dicionário mapeando chaves para o dado recuperado da linha correspondente da tabela.
             Cada linha é representada como uma tupla de strings. Por exemplo: 

             {b'Serak': ('Rigel VII', 'Preparer'),
              b'Zim': ('Irk', 'Invader'),
              b'Lrrr': ('Omicron Persei 8', 'Emperor')}

             Chaves retornadas são sempre bytes. Se uma chave do argumento keys esteja 
             faltando no dicionário, então esta linha não foi encontrada na tabela
             (e require_all_keys deve ter sido Falso).

         Raises:
             IOError: Um erro ocorreu ao acessar a smalllltable.
         """

#### 1.8.4 Classes

Classes devem ter uma _docstring_ abaixo da definição da classe. Se sua classe tem atributos públicos, eles devem ser documentados aqui na seção `Atributos` e seguir a mesma formatação de _Args_ na seção _Funções e Métodos_.

     class SampleClass:
         """Resumo da classe aqui.

         Informação detalhada da classe....
         Informação detalhada da classe....

         Attributes:
             a: Um inteiro que será multiplicado por b.
             b: Um inteiro que será multiplicado por a.
         """

         def __init__(self, a: int, b: int):
             """Inicia SampleClass com blah."""
             self.a = a
             self.b = b

         def multiplication(self):
             """Performa a operação multiplicação."""
        
             return self.a*self.b


 



































