print("base ^ expoente:")
base=int(input("Base: "))
expoente=int(input("Expoente: "))

potencia=1
count=1

while count<=5:
    potencia *= base
    count += 1 
print(base,"^",expoente,"=",potencia)