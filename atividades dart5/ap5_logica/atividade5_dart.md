# Estruturas Condicionais e Laços de Repetição em Dart

## 1. Qual a diferença entre usar `if`, `else if` e `else`?

Essas estruturas são usadas para **tomada de decisão** no programa.

### `if`

O `if` executa um bloco de código **somente se uma condição for verdadeira**.

Exemplo:

```dart
int idade = 18;

if (idade >= 18) {
  print("Maior de idade");
}
```

Se a condição for verdadeira (`idade >= 18`), o código será executado.

---

### `else if`

O `else if` serve para testar **outras condições**, caso o `if` anterior seja falso.

Exemplo:

```dart
int nota = 7;

if (nota >= 9) {
  print("Excelente");
}
else if (nota >= 6) {
  print("Aprovado");
}
```

Aqui:

- Primeiro verifica `nota >= 9`
- Se for falso, verifica `nota >= 6`

---

### `else`

O `else` executa quando **nenhuma condição anterior é verdadeira**.

Exemplo:

```dart
int nota = 4;

if (nota >= 7) {
  print("Aprovado");
}
else {
  print("Reprovado");
}
```

---

### Resumo

| Estrutura | Função |
|-----------|---------|
| `if` | Testa primeira condição |
| `else if` | Testa condições adicionais |
| `else` | Executa caso nenhuma condição seja atendida |

---

## 2. Quais cuidados tenho que ter com `if` e `else`?

### 1. Evitar condições redundantes

Errado:

```dart
if (idade >= 18) {
}
else if (idade >= 16) {
}
else if (idade >= 15) {
}
```

As condições devem ter lógica coerente.

---

### 2. Cuidado com operadores lógicos

Exemplo incorreto:

```dart
if (idade > 18 || idade < 60)
```

Quase sempre será verdadeiro.

Verifique se deve usar:

- `&&` → E lógico
- `||` → OU lógico

---

### 3. Não exagerar em muitos `if else`

Muito código encadeado dificulta manutenção.

Em alguns casos, `switch` pode ser melhor.

---

### 4. Sempre usar chaves `{}`

Mesmo em blocos simples.

Evita erros futuros.

Correto:

```dart
if (ativo) {
  print("Ligado");
}
```

---

## 3. Qual a importância do `break` em um `switch case`?

O `break` interrompe a execução do `switch`.

Exemplo:

```dart
int opcao = 2;

switch (opcao) {
  case 1:
    print("Cadastrar");
    break;

  case 2:
    print("Editar");
    break;

  default:
    print("Inválido");
}
```

Sem `break`, outros casos poderiam continuar executando dependendo da linguagem.

Ele serve para:

- finalizar o caso atual;
- impedir execução indesejada.

---

## 4. Quando devo usar `switch` em vez de vários `if else`?

Use `switch` quando estiver comparando **uma variável com vários valores fixos**.

### Melhor com `switch`

```dart
String dia = "segunda";

switch(dia) {
  case "segunda":
    print("Trabalho");
    break;

  case "domingo":
    print("Descanso");
    break;
}
```

---

### Melhor com `if else`

Quando existem condições complexas.

Exemplo:

```dart
if (idade >= 18 && salario > 2000)
```

---

### Regra prática

Use:

- `switch` → muitos valores específicos.
- `if else` → condições lógicas complexas.

---

## 5. Qual a diferença entre `for` tradicional e `for...in`?

### `for` tradicional

Usado quando precisamos controlar índice, início, fim e incremento.

Exemplo:

```dart
for (int i = 0; i < 5; i++) {
  print(i);
}
```

Possui:

- inicialização;
- condição;
- incremento.

---

### `for...in`

Percorre coleções automaticamente.

Exemplo:

```dart
List<String> nomes = ["Ana","Pedro","Carlos"];

for (var nome in nomes) {
  print(nome);
}
```

Não precisamos controlar índice.

---

### Resumo

| Tipo | Uso |
|------|-----|
| `for` | Controle total |
| `for...in` | Percorrer listas/coleções |

---

## 6. Como repetir um bloco de código um número específico de vezes?

Usamos geralmente o `for`.

Exemplo:

```dart
for(int i=1;i<=5;i++) {
  print("Executando...");
}
```

Executará exatamente 5 vezes.

O `for` é ideal quando já sabemos a quantidade de repetições.

---

## 7. Quais os riscos de usar `while` sem condição adequada?

O principal risco é criar um **loop infinito**.

Exemplo perigoso:

```dart
while(true) {
  print("Nunca para");
}
```

Problemas:

- consumo excessivo de CPU;
- travamento do programa;
- uso desnecessário de memória.

---

Exemplo correto:

```dart
int contador = 0;

while(contador < 5) {
  print(contador);
  contador++;
}
```

Existe condição de parada.

---

## 8. Quando é adequado usar `for` e usar `while`?

### Use `for`

Quando sabemos previamente o número de repetições.

Exemplo:

```dart
for(int i=0;i<10;i++)
```

---

### Use `while`

Quando não sabemos quantas repetições serão necessárias.

Exemplo:

```dart
while(usuarioNaoLogou) {
}
```

Muito comum em:

- validações;
- leitura de dados;
- menus.

---

## 9. Qual a diferença entre `break` e `continue`?

### `break`

Encerra completamente o loop.

Exemplo:

```dart
for(int i=0;i<10;i++) {

  if(i==5){
    break;
  }

  print(i);
}
```

Saída:

```
0
1
2
3
4
```

---

### `continue`

Pula apenas a iteração atual.

Exemplo:

```dart
for(int i=0;i<6;i++) {

  if(i==3){
    continue;
  }

  print(i);
}
```

Saída:

```
0
1
2
4
5
```

---

### Resumo

| Comando | Função |
|----------|---------|
| `break` | encerra o loop |
| `continue` | pula uma repetição |

---

## 10. Como usar `break` para sair de um loop aninhado?

Loop aninhado = loop dentro de loop.

Exemplo:

```dart
for(int i=0;i<3;i++) {

  for(int j=0;j<3;j++) {

    if(j==1){
      break;
    }

    print("$i $j");
  }

}
```

O `break` encerra o loop interno.

---

Para sair totalmente pode usar **labels**.

Exemplo:

```dart
externo:
for(int i=0;i<3;i++) {

  for(int j=0;j<3;j++) {

    if(i==1 && j==1){
      break externo;
    }

  }
}
```

Isso encerra ambos os loops.

---

## 11. Em quais situações usar `continue`?

Útil quando queremos **ignorar certos valores**.

Exemplo:

Ignorar números pares.

```dart
for(int i=1;i<=10;i++) {

  if(i%2==0){
    continue;
  }

  print(i);
}
```

Saída:

```
1
3
5
7
9
```

---

Também é útil para:

- ignorar dados inválidos;
- pular registros vazios;
- filtrar informações durante loops.

---

## Conclusão

Estruturas condicionais e laços são fundamentais em Dart.

- `if`, `else if`, `else` → tomada de decisão.
- `switch` → múltiplos valores fixos.
- `for` → repetições conhecidas.
- `while` → repetições condicionais.
- `break` → encerra execução.
- `continue` → pula iteração.

Usar corretamente essas estruturas melhora:

- organização;
- legibilidade;
- desempenho;
- manutenção do código.