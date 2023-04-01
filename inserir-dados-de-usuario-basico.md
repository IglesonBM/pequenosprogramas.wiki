nome=(input("Nome: "))
idade=int(input("Idade: "))
salario=int(input("Salário deve ser maior que zero: "))
sexo=input("Gênero(f para femino ou m par masculino): ")
estado_civil=input("Estado civil(s para solteiro, c para casado, v para viuvo, d para divorciado): ")

while len(nome)<=3:
    print("\n\nSeu nome deve mais de 3 caracteres!")
    print("Tente de novo!\n")
    nome=input("Nome: ")

while (idade<0) or (idade>150):
    print("Idade deve ser menor!")
    idade=int(input("Idade: "))
    
while (salario<0):
    print("Salário deve ser maior que zero!")
    salario=int(input("Salário: "))
    
while (sexo!="f") and (sexo!="m"):
    print("Ou é f ou é m. Insira novamente: ")
    sexo=input(" ")
    
print("Nome: ",nome)
print("Idade: ", idade, "anos!")
print("Salário: ", salario)
print("Sexo: ", sexo)
print("Estado civil: ",estado_civil)