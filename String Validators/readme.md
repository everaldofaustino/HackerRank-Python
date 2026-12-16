"""


# String Validators — Python

Solução para o desafio **String Validators** do HackerRank.

## 📋 Descrição

Dada uma string `S`, verificar se ela contém:

1. Caracteres **alfanuméricos** (`a-z`, `A-Z`, `0-9`)
2. Caracteres **alfabéticos** (`a-z`, `A-Z`)
3. **Dígitos** (`0-9`)
4. Caracteres **minúsculos** (`a-z`)
5. Caracteres **maiúsculos** (`A-Z`)

## 📥 Entrada

Uma única linha contendo a string `S`.

**Restrições:** `1 ≤ len(S) ≤ 1000`

## 📤 Saída

Cinco linhas, cada uma com `True` ou `False`:

| Linha | Verificação |
|-------|-------------|
| 1 | Contém alfanumérico? |
| 2 | Contém alfabético? |
| 3 | Contém dígito? |
| 4 | Contém minúscula? |
| 5 | Contém maiúscula? |

## 🧪 Exemplo

**Entrada:**
```
qA2
```

**Saída:**
```
True
True
True
True
True
```

## 🔍 Explicação

- **`any()`** retorna `True` se **pelo menos um** elemento do iterável for verdadeiro.
- **`isalnum()`** — verifica se o caractere é alfanumérico.
- **`isalpha()`** — verifica se o caractere é alfabético.
- **`isdigit()`** — verifica se o caractere é um dígito.
- **`islower()`** — verifica se o caractere é minúsculo.
- **`isupper()`** — verifica se o caractere é maiúsculo.

A combinação `any(c.metodo() for c in s)` percorre cada caractere da string e retorna `True` assim que encontra um caractere que satisfaça a condição — ou `False` se nenhum satisfizer.

## ⚠️ Observação importante

Os métodos `islower()` e `isupper()` retornam `True` apenas para **caracteres alfabéticos** — dígitos e símbolos são ignorados nessa verificação. Por isso, em `'abcd123#'`, `islower()` retorna `True` (há letras minúsculas), enquanto `isupper()` retorna `False`.

## 🚀 Como executar

```bash
python solution.py
```

## 🏷️ Tags

`python` `hackerrank` `string` `validators` `any` `isalnum` `isalpha` `isdigit` `islower` `isupper`



