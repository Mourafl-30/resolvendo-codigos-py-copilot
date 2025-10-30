1 - Concatenando Dados 🐾
Descrição: Vamos receber dois dados diferentes do usuário e concatena-los em uma única string?!

# Recebendo os dados
dado1 = input("Digite o primeiro dado: ")
dado2 = input("Digite o segundo dado: ")

# Concatenando os dados
resultado = dado1 + " " + dado2

# Exibindo o resultado
print("Resultado da concatenação:", resultado)

2 - Repetindo Textos ✏️
Descrição: Agora vamos solicitar uma string e um número inteiro como entrada. Depois teremos que retornar a string repetida o número de vezes informado.

# Solicita a string e o número inteiro
texto = input("Digite uma string: ")
quantidade = int(input("Digite um número inteiro: "))

# Repete a string conforme o número informado
resultado = texto * quantidade

# Exibe o resultado
print("Resultado:", resultado)

3 - Operações Matemáticas Simples 📐
Descrição: Vamos solicitar como entrada dois números e depois vamos realizar uma operação simples entre eles.

# Solicita os dois números
num1 = float(input("Digite o primeiro número: "))
num2 = float(input("Digite o segundo número: "))

# Exibe as operações
print("Soma:", num1 + num2)
print("Subtração:", num1 - num2)
print("Multiplicação:", num1 * num2)
print("Divisão:", num1 / num2 if num2 != 0 else "Divisão por zero não é permitida")

4 - Verificando Números Pares e Ímpares 🧮
Descrição: Como entrada, receba um número inteiro e verifique se ele é par ou ímpar. Uma dica é: Utilize condicionais para realizar a verificação e, se possível, faça uso do Github Copilot(ou outra IA) para otimizar a estrutura do código.

# Solicita um número inteiro
numero = int(input("Digite um número inteiro: "))

# Verifica se é par ou ímpar
if numero % 2 == 0:
    print(f"{numero} é par.")
else:
    print(f"{numero} é ímpar.")
``

5 - Calculando Média de Notas 📚
Descrição: Agora vamos calcular a média de três notas fornecidas na entrada do usuário. Uma dica é: Utilize operadores aritméticos para realizar o cálculo da média.

# Solicita as três notas
nota1 = float(input("Digite a primeira nota: "))
nota2 = float(input("Digite a segunda nota: "))
nota3 = float(input("Digite a terceira nota: "))

# Calcula a média
media = (nota1 + nota2 + nota3) / 3

# Exibe o resultado
print(f"A média das notas é: {media:.2f}")

6 - Verificando Palíndromos 🔄
Descrição: Vamos testar se uma palavra é um palíndromo?! Uma dica é: Utilize conceitos de manipulação de strings para inverter a palavra e comparar com a original.

# Solicita a palavra
palavra = input("Digite uma palavra: ")

# Verifica se é palíndromo
if palavra == palavra[::-1]:
    print(f"'{palavra}' é um palíndromo!")
else:
    print(f"'{palavra}' não é um palíndromo.")
