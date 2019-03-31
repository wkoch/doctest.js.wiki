# Notas
* Testes ficam em comentários no mesmo arquivo do código.
* 

```javascript
/* doctest soma

# Soma aceita dois números e retorna a soma.

## Soma números positivos.
- A soma de 0 + 1 é 1.
- A soma de 1 + 1 é 2.
- A soma de 5 + 6 é 11.
- A soma de 5 + 5 é 1. // Claramente errado.

## Soma números negativos.
- A soma de -1 + 1 é 0.
- A soma de 5 + -9 é -4.
- A soma de -1 + 0 é -1.
*/

export function soma(a, b) {
  return a+b;
}
```

No terminal:
```bash
$ doctest

Soma aceita dois números e retorna a soma.
  > Soma números positivos: P P P F
  > Soma números negativos: P P P

7 Testes executados, 6 Passaram, 1 Falhou:
  > Soma números positivos:
      Experado: A soma de 5 + 5 é **1**.
      Recebido: A soma de 5 + 5 é **10**.
```

## Sintaxe flexível

A Sintaxe pode ser adaptada facilmente, os mesmos testes poderiam rodar assim:

```javascript
/* doctest soma

# Soma aceita dois números e retorna a soma.

## Soma números positivos.
- 0 + 1 = 1.
- 1 + 1 = 2.
- 5 + 6 = 11.

## Soma números negativos.
- (-1 + 1) => 0.
- (5 + -9) => -4.
- (-1 + 0) => -1.
*/

export function soma(a, b) {
  return a+b;
}
```