# Sistema Vet Pet — Adoção e Cuidados Veterinários

Este repositório contém uma aplicação simples em Java desenvolvida como parte de uma atividade académica sobre os princípios de desenho de software **GRASP** (General Responsibility Assignment Software Patterns). O objetivo principal é consolidar o entendimento prático sobre a atribuição de responsabilidades em sistemas orientados a objetos.

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Java
* **IDE Recomendada:** Apache NetBeans

## 🎯 Padrões GRASP Implementados

O sistema foi estruturado seguindo rigorosamente os princípios do GRASP, com foco em dois padrões específicos:

### 1. Padrão Controller (Controlador)
* **Onde foi aplicado:** Na classe `VetPetController`.
* **Justificação:** A classe `VetPetController` atua como intermediária entre a interface com o utilizador (simulada na classe `Main`) e a camada de lógica de negócio (`CentroAdocao`). Ela recebe os eventos do sistema (como a solicitação de uma adoção) e delega a execução para as entidades competentes. Isto garante o **Baixo Acoplamento (Low Coupling)** e a **Alta Coesão (High Cohesion)**, pois a interface não precisa de conhecer os detalhes internos do processamento de dados.

### 2. Padrão Creator (Criador)
* **Onde foi aplicado:** No método `registrarAdocao` dentro da classe `CentroAdocao`.
* **Justificação:** Segundo o princípio Creator, uma classe B deve ser responsável por criar instâncias de uma classe A se B contém, agrega ou regista objetos de A. Como a classe `CentroAdocao` possui e gere a lista interna de adoções (`List<Adocao>`), ela é a candidata ideal e legítima para instanciar os objetos da classe `Adocao`.

---

## 📂 Estrutura de Classes

* **`Main`:** Simula a camada de apresentação/interface, interagindo exclusivamente com o controlador.
* **`VetPetController`:** O controlador que coordena o fluxo da aplicação.
* **`CentroAdocao`:** A entidade especialista de negócio encarregue de gerir as adoções.
* **`Pet` e `Adocao`:** Classes de domínio que representam as entidades do sistema.

---

## 🚀 Como Executar o Projeto

### No Apache NetBeans:
1. Clone ou descarregue os ficheiros deste repositório.
2. Abra o NetBeans e crie um novo projeto Java Application chamado `VetPet` (certificando-se de desmarcar a opção de criar a classe principal de forma automática).
3. No pacote padrão (`<default package>`), crie uma classe chamada `Main`.
4. Copie o código do ficheiro `Main.java` e cole-o na IDE.
5. Clique com o botão direito no ficheiro `Main.java` e selecione **Run File** (ou utilize o atalho `Shift + F6`).

### Via Terminal:
1. Navegue até à pasta onde se encontra o ficheiro `Main.java`.
2. Compile o código:
```bash
   javac Main.java
