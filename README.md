O projeto tem como objetivo a criação de um aplicativo que calcula o IMC do usuário por meio das informações inseridas nos campos "peso" e "altura".

OBJETIVO:
•	Criação de um aplicativo de cálculo de IMC exercitando a linguagem Kotlin.

TECNOLOGIA UTILIZADA:
KOTLIN (https://kotlinlang.org/)

ESTRUTURA:
O repositório está organizado com a aplicação no caminho da pasta app/src/main/java/br/com/fiap/imc/MainActivity.kt
O usuário possui dois campos para preencher: peso (em Kg) e altura (em cm)
Preenchendo os dois, basta o usuário clicar no botão "CALCULAR", que o aplicativo entregará o IMC e a classificação do IMC para o usuário, levando em conta o peso e a altura registrados.

No caminho app/src/main/java/br/com/fiap/imc/CalculoImc.kt temos a pasta de funções do aplicativo:

Função “calcularIMC” – uma função que tem como parâmetro dois atributos Double chamados de "pesoUsuario" e "alturaUsuario" e que retorna um valor double que será o IMC do usuário, representado pela variável "imc"
nela, a variável "imc" recebe a divisão do parâmetro "pesoUsuario" pelo parâmentro "alturaUsuario" que antes é dividido por 100 e elevado ao quadrado, em seguida, a função retorna a variável "imc".

Função "determinarClassificacaoIMC" - uma função que tem como parâmetro um atributo Double "imc" e que retorna um valor string que será a classificação do IMC do usuário ("abaixo do peso, peso ideal, acima do peso...").
ela utiliza uma cadeia "if-else" que decide qual string será retornada levando em conta o parâmetro "imc".


Código fonte principal para a execução das funções.
COMO FUNCIONA:
•	O usuário digita seu peso (em kg) e sua altura (em cm) nos respectivos campos e clica no botão "CALCULAR"
•	O app mostra no card verde abaixo tanto o IMC do usuário, quanto a classificação dele, com base na altura e peso que ele digitou.

AUTOR:
João Pedro Pereira Requejo
