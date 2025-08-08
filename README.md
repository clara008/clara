# clara
# Compara idade e imprime mensagem criança, adolecente ou adulto
nome = str(input('Digite seu nome: '))
idade = int(input('Digite sua idade: '))

if idade <= 13:
    print('{}, você ainda é criança!'.format(nome))
elif idade <= 17:
    print('{}, você ainda é adolecente!'.format(nome))
else:
    print('{}, você já é adulto!'.format(nome))
