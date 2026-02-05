# 💰 Sistema Bancário em C

Projeto desenvolvido em linguagem C que simula um sistema bancário via terminal,
permitindo o gerenciamento completo de contas e operações financeiras.

O sistema implementa regras reais de negócio, validações de dados e controle
do status das contas (ativas ou encerradas).

---

## 🧩 Funcionalidades
- Abertura de conta bancária
- Validação de nome, CPF e telefone
- Depósito
- Saque
- Transferência entre contas
- Consulta de dados por número/agência ou CPF
- Atualização de dados do cliente
- Listagem de contas (ativas, encerradas ou todas)
- Encerramento de conta com validações

---

## 🛠 Tecnologias e Conceitos Utilizados
- Linguagem C (C99)
- Structs
- Ponteiros
- Vetores
- Validação de entrada de dados
- Regras de negócio
- Menu interativo em terminal

---

## ▶️ Como compilar e executar

### Linux / macOS / Windows (GCC)

Compile o programa:
```bash
gcc src/banco.c -o banco
Execute:
./banco      # Linux/macOS
banco.exe    # Windows
