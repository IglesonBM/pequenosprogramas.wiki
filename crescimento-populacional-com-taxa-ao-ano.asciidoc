popA=int(input("A população A: "))
while popA<0:
    print("É necessário populaçao maior que 0")
    popA=float(input("A população A: "))
taxaA=int(input("A taxa de crescimento da população B: "))
popB=float(input("A população B: "))
while popB<0:
    print("É necessário populaçao maior que 0")
    popB=int(input("A população A: "))
taxaB=float(input("A taxa de crescimento da população B: "))

ano=0
while popA<popB:
    ano += 1
    popA=int((1+(taxaA/100))*popA)
    popB=int((1+(taxaB/100))*popB)
    print("o ano %d: "% ano)
    print("População A %d" % popA)
    print("População B %d" % popB)
    
print("ultrapassa no ano: ", ano)
