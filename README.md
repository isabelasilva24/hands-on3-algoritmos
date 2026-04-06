ATIVIDADE HANDS ON 3 

LISTA - PROBLEMAS -> INICIANTES
LINGUAGEM = PYTHON

1001:
try:
    valores = input().split()
    
    if len(valores) == 2:
        A, B = map(int, valores)
    else:
        A = int(valores[0])
        B = int(input())

except:
    A = int(input())
    B = int(input())

X = A + B

print("X = {}".format(X))
