# 🐉 Old Dragon RPG - Criador de Personagens em C#

Projeto desenvolvido em C# com o objetivo de simular a criação de personagens no sistema de RPG **Old Dragon**, aplicando conceitos de programação orientada a objetos.

---

## 📌 Sobre o projeto

Este programa permite criar um personagem de RPG através de um sistema interativo no console, onde o usuário pode:

* Escolher o nome do personagem
* Selecionar uma classe
* Definir os atributos utilizando diferentes métodos
* Visualizar os atributos com seus modificadores
* Calcular automaticamente os pontos de vida (HP)

O foco do projeto é representar fielmente a estrutura básica do sistema **Old Dragon**, sem implementar regras complexas de mecânica.

---

## 🧱 Estrutura do Projeto

```
OldDragonRPG/
 ├── Program.cs
 ├── Personagem.cs
 ├── Classe.cs
 ├── Atributos.cs
 ├── GeradorAtributos.cs
 ├── FabricaClasses.cs
```

---

## ⚙️ Funcionalidades

### 🎲 Geração de Atributos

O sistema possui três formas de geração de atributos:

* **3d6** → Soma de 3 dados de 6 lados
* **4d6 (descarta o menor)** → Método mais equilibrado
* **Valores fixos** → (15, 14, 13, 12, 10, 8)

---

### 🧠 Modificadores

Cada atributo possui um modificador calculado pela fórmula:

```
(valor - 10) / 2
```

---

### 🧙 Classes (Old Dragon)

O sistema implementa as classes principais do Old Dragon:

* Guerreiro
* Mago
* Clérigo
* Ladrão

Cada classe possui:

* Descrição
* Lista de características (sem mecânicas complexas)

---

### ❤️ Pontos de Vida (HP)

O HP é calculado com base na constituição do personagem:

```
HP = 10 + modificador de Constituição
```

---

## 🚀 Como executar o projeto

1. Clone o repositório:

```
git clone https://github.com/seu-usuario/seu-repositorio.git
```

2. Acesse a pasta do projeto:

```
cd OldDragonRPG
```

3. Execute o projeto:

```
dotnet run
```

---

## 💻 Tecnologias utilizadas

* C#
* .NET
* Programação Orientada a Objetos (POO)

---

## 🎯 Objetivo acadêmico

Este projeto foi desenvolvido como atividade prática com o objetivo de:

* Aplicar conceitos de orientação a objetos
* Trabalhar com organização de código em camadas
* Simular um sistema baseado em regras de RPG
* Desenvolver lógica de programação

---

## 🧠 Conceitos aplicados

* Classes e objetos
* Encapsulamento
* Separação de responsabilidades
* Estrutura em camadas (Models / Services)

---

## 📄 Observações

* O projeto não implementa todas as regras completas do sistema Old Dragon
* O foco está na representação estrutural e lógica básica
* As classes possuem apenas descrição, conforme solicitado na atividade

---

## ✍️ Autor

Desenvolvido por Gabriel Nogueira
