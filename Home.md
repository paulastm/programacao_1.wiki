# Códigos exemplos para aulas de Programação 1 com python.

## Estrutura condicional: 
1) Cálculo das raízes de uma equação de 2o. grau.

## Estrutura de repetição: 
1) 2520 é o menor número que pode ser dividido por cada um dos números de 1 até 10 sem qualquer resto. Qual é o menor número positivo que é igualmente divisível por todos os números de 1 até 20? Duas soluções diferentes a seguir. É possível melhorar?

Solução 1: 

```python
y=0
cont=0
while cont!=20: 
         y+=1
         cont=0
         for z in range (1,21):
            if y%z==0:
             cont+=1
print (y)
```

***

Solução 2: _Amanda, obrigada!_

```python
n=0
status=True
while status:
	divisor=1
	n=n+1
	continua=True
	while continua and divisor<=20:
		if n%divisor!=0:
			continua=False
		else:
			divisor=divisor+1
	
	if continua:
		status=False

print(n)
```

## Exemplos com listas: 		
1)


## Exemplos com modularização:
1) Cálculo do fatorial:

```python
def fatorial (numero):
    fat = 1
    c = 1
    while c <= numero:
        fat = fat * c
        c = c + 1
    return fat

n=int(input())
resposta = fatorial (n)
print(n,"!=", resposta)
```

## Exemplos de recursividade:
1) Cálculo da potência
```python
def potencia(base, expoente):
	if expoente==0:
		return 1
	else:
		return base * potencia(base,expoente-1)
```
2) Imprimir os números naturais de 0 até n. 
Exemplo: 0 2 3 4
```python
def imprime(n) : 
	if n==0:
		print(n)
	else:
		imprime(n-1)
		print(n)
```
3) Soma dos elementos de um vetor. n é a quantidade de elementos.
```python
#não usa slicing
def somaVetor(lista, n):
	if n==1:
		return lista[n-1]
	else:
		return  lista[n-1]+somaVetor(lista,n-1)
```