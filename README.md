# 🎟️ Sistema de Verificação para Evento

Este projeto em Python implementa um sistema simples de verificação de entrada em um evento, considerando **idade mínima** e **status VIP**.  
O objetivo é praticar estruturas de controle, funções e boas práticas de organização de projetos com **Poetry**.

---

## 🚀 Funcionalidades
- Verificação de idade:
  - Permite entrada apenas para maiores de 18 anos.
  - Exibe mensagem de negação para menores de idade.
- Verificação de convidados VIP:
  - Lista pré-definida de convidados VIP.
  - Mensagem especial para convidados VIP.
- Fluxo principal:
  - Pergunta idade e nome do usuário.
  - Permite encerrar digitando `sair`.
  - Valida entradas numéricas e trata erros.

---

## 📂 Estrutura do Projeto
```
sistema-de-verificacao-para-evento/
│
├── main.py              # Programa principal
├── pyproject.toml       # Configuração do Poetry
├── README.md            # Documentação do projeto
└── .gitignore           # Arquivos/pastas ignorados pelo Git
```

---

## 🔧 Instalação e Configuração

### 1. Clonar o repositório
```bash
git clone https://github.com/Li-code1/sistema-de-verificacao-para-evento.git
cd sistema-de-verificacao-para-evento
```

### 2. Instalar dependências com Poetry
```bash
poetry install
```

### 3. Ativar ambiente virtual
```bash
poetry shell
```

---

## ▶️ Executando o Projeto
No terminal, dentro do ambiente virtual:
```bash
python main.py
```

---

## 📝 Exemplo de Uso
```
Qual a sua idade? 17
Entrada negada. Este evento é apenas para maiores de idade.

Qual a sua idade? 25
Entrada permitida. Bem-vindo ao evento!
Qual o seu nome? Alice
Você é um convidado VIP! Aproveite o evento com acesso especial.
```

---

## 📌 Tecnologias Utilizadas
- Python 3.x
- Poetry (gerenciador de dependências)
- Git/GitHub

---

## 📄 Licença
Este projeto é de uso livre para fins de estudo e aprendizado.
```

---
