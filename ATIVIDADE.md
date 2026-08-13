# Abstract Factory em um ambiente escolar

Este projeto demonstra o padrão de projeto **Abstract Factory** usando dois tipos de escola:

- Escola pública
- Escola privada

Cada fábrica cria uma família de objetos compatíveis:

- Professor
- Material didático
- Avaliação

## Ideia principal

A classe `SalaDeAula` não precisa saber qual classe concreta será criada.

Ela trabalha apenas com a interface `EscolaFactory`.

```java
public SalaDeAula(EscolaFactory factory) {
    this.professor = factory.criarProfessor();
    this.material = factory.criarMaterialDidatico();
    this.avaliacao = factory.criarAvaliacao();
}
```

Ao receber uma `EscolaPublicaFactory`, a sala recebe todos os elementos da escola pública.

Ao receber uma `EscolaPrivadaFactory`, a sala recebe todos os elementos da escola privada.

## Estrutura do padrão

| Papel no padrão | Classe no projeto |
|---|---|
| Abstract Factory | `EscolaFactory` |
| Concrete Factory | `EscolaPublicaFactory` |
| Concrete Factory | `EscolaPrivadaFactory` |
| Abstract Product | `Professor` |
| Abstract Product | `MaterialDidatico` |
| Abstract Product | `Avaliacao` |
| Concrete Product | `ProfessorEscolaPublica` |
| Concrete Product | `ProfessorEscolaPrivada` |
| Cliente | `SalaDeAula` |

## Diagrama simplificado

```mermaid
classDiagram
    class EscolaFactory {
        <<interface>>
        +criarProfessor()
        +criarMaterialDidatico()
        +criarAvaliacao()
    }

    class EscolaPublicaFactory
    class EscolaPrivadaFactory
    class Professor
    class MaterialDidatico
    class Avaliacao
    class SalaDeAula

    EscolaFactory <|.. EscolaPublicaFactory
    EscolaFactory <|.. EscolaPrivadaFactory

    SalaDeAula --> EscolaFactory
    EscolaFactory --> Professor
    EscolaFactory --> MaterialDidatico
    EscolaFactory --> Avaliacao
```

## Como executar

Requisitos:

- Java 17 ou superior
- Maven

Na pasta do projeto:

```bash
mvn compile
mvn exec:java
```

Também é possível executar a classe `Aplicacao.java` diretamente pela IDE.

## Exemplo de saída

```text
Escolha o tipo de escola:
1 - Escola pública
2 - Escola privada
Opção: 1

=== INÍCIO DA AULA ===
Professor da escola pública se apresenta à turma.
Ensino com foco no currículo da rede pública.
Livro didático e apostila fornecidos pela rede pública.
Avaliação bimestral padronizada da rede pública.
=== FIM DA AULA ===
```

## Atividade prática para os alunos

### Objetivo da atividade

Você recebeu um projeto Java que já possui duas famílias de objetos: **Escola Pública** e **Escola Privada**. Cada família possui Professor, Material Didático e Avaliação.

O objetivo é acrescentar uma terceira família chamada **Escola Técnica** e compreender como o padrão **Abstract Factory** mantém os objetos de cada família relacionados.

> **Importante:** você não precisa dominar Java para iniciar. Siga os passos, observe os arquivos existentes e use-os como modelo.

---

## Parte 1 — Execute antes de alterar

No terminal, entre na pasta em que está o arquivo `pom.xml` e execute:

```bash
mvn compile
mvn exec:java
```

Teste as opções `1 - Escola pública` e `2 - Escola privada`.

### Pergunta 1

**O que muda na saída quando você escolhe Escola Pública ou Escola Privada?**

Responda com suas próprias palavras.

---

# Parte 2 — Criar a Escola Técnica

Crie os novos arquivos dentro de:

```text
src/main/java/br/com/escola/
```

A nova família será:

```text
EscolaTecnicaFactory
        |
        +-- ProfessorEscolaTecnica
        +-- MaterialEscolaTecnica
        +-- AvaliacaoEscolaTecnica
```

## Passo 1 — ProfessorEscolaTecnica.java

Observe primeiro os arquivos `Professor.java`, `ProfessorEscolaPublica.java` e `ProfessorEscolaPrivada.java`.

Depois crie `ProfessorEscolaTecnica.java`:

```java
package br.com.escola;

public class ProfessorEscolaTecnica implements Professor {

    @Override
    public void apresentar() {
        System.out.println("Professor da escola técnica se apresenta à turma.");
    }

    @Override
    public void ensinar() {
        System.out.println("Ensino com atividades práticas e uso de laboratório.");
    }
}
```

Observe a linha:

```java
implements Professor
```

Ela indica que a classe segue o contrato definido pela interface `Professor`.

## Passo 2 — MaterialEscolaTecnica.java

Observe `MaterialDidatico.java`, `MaterialEscolaPublica.java` e `MaterialEscolaPrivada.java`.

Crie `MaterialEscolaTecnica.java`:

```java
package br.com.escola;

public class MaterialEscolaTecnica implements MaterialDidatico {

    @Override
    public void disponibilizar() {
        System.out.println("Apostila técnica, equipamentos e material de laboratório disponibilizados.");
    }
}
```

## Passo 3 — AvaliacaoEscolaTecnica.java

Observe `Avaliacao.java`, `AvaliacaoEscolaPublica.java` e `AvaliacaoEscolaPrivada.java`.

Crie `AvaliacaoEscolaTecnica.java`:

```java
package br.com.escola;

public class AvaliacaoEscolaTecnica implements Avaliacao {

    @Override
    public void aplicar() {
        System.out.println("Avaliação prática realizada por meio de projeto e atividade de laboratório.");
    }
}
```

## Passo 4 — EscolaTecnicaFactory.java

Observe `EscolaFactory.java`, `EscolaPublicaFactory.java` e `EscolaPrivadaFactory.java`.

Crie `EscolaTecnicaFactory.java`:

```java
package br.com.escola;

public class EscolaTecnicaFactory implements EscolaFactory {

    @Override
    public Professor criarProfessor() {
        return new ProfessorEscolaTecnica();
    }

    @Override
    public MaterialDidatico criarMaterialDidatico() {
        return new MaterialEscolaTecnica();
    }

    @Override
    public Avaliacao criarAvaliacao() {
        return new AvaliacaoEscolaTecnica();
    }
}
```

Essa fábrica reúne toda a família da Escola Técnica.

---

# Parte 3 — Acrescentar a opção no menu

Abra `Aplicacao.java`.

Acrescente:

```java
System.out.println("3 - Escola técnica");
```

Depois altere a escolha da fábrica para incluir:

```java
} else if (opcao == 3) {
    factory = new EscolaTecnicaFactory();
```

O trecho completo poderá ficar assim:

```java
if (opcao == 1) {
    factory = new EscolaPublicaFactory();
} else if (opcao == 2) {
    factory = new EscolaPrivadaFactory();
} else if (opcao == 3) {
    factory = new EscolaTecnicaFactory();
} else {
    System.out.println("Opção inválida.");
    scanner.close();
    return;
}
```

---

# Parte 4 — Testar

Execute novamente:

```bash
mvn compile
mvn exec:java
```

Agora deverá aparecer:

```text
1 - Escola pública
2 - Escola privada
3 - Escola técnica
```

Digite `3` e observe se todos os objetos criados pertencem à Escola Técnica.

---

# Parte 5 — Código com erro proposital

Analise o código abaixo. **Não corrija imediatamente. Primeiro identifique o problema.**

```java
package br.com.escola;

public class EscolaTecnicaFactory implements EscolaFactory {

    @Override
    public Professor criarProfessor() {
        return new ProfessorEscolaTecnica();
    }

    @Override
    public MaterialDidatico criarMaterialDidatico() {
        return new MaterialEscolaPrivada(); // ERRO PROPOSITAL
    }

    @Override
    public Avaliacao criarAvaliacao() {
        return new AvaliacaoEscolaTecnica();
    }
}
```

### Pergunta 2 — Onde está o problema?

**Por que usar `MaterialEscolaPrivada` dentro de `EscolaTecnicaFactory` não é adequado?**

### Pergunta 3 — O programa compila?

Sabendo que `MaterialEscolaPrivada` implementa `MaterialDidatico`, responda:

**O Java necessariamente apresentará erro de compilação ou esse é principalmente um erro de projeto/design? Explique.**

### Pergunta 4 — Como corrigir?

Complete:

```java
@Override
public MaterialDidatico criarMaterialDidatico() {
    return new __________________________();
}
```

---

# Parte 6 — Identifique os elementos do padrão

Complete a tabela:

| Elemento | Classe no projeto |
|---|---|
| Abstract Factory | __________________________ |
| Concrete Factory da escola pública | __________________________ |
| Concrete Factory da escola privada | __________________________ |
| Concrete Factory da escola técnica | __________________________ |
| Abstract Product Professor | __________________________ |
| Abstract Product Material | __________________________ |
| Abstract Product Avaliação | __________________________ |
| Cliente que utiliza a fábrica | __________________________ |

---

# Parte 7 — Perguntas de compreensão

### Pergunta 5
**Qual é a função da interface `EscolaFactory`?**

### Pergunta 6
**Qual é a diferença entre `EscolaFactory` e `EscolaTecnicaFactory`?**

### Pergunta 7
**Por que `SalaDeAula` não precisa saber se está trabalhando com uma escola pública, privada ou técnica?**

### Pergunta 8
Observe:

```java
Professor professor;
```

em vez de:

```java
ProfessorEscolaTecnica professor;
```

**Qual vantagem existe em programar usando a interface `Professor`?**

### Pergunta 9
**Ao acrescentar `EscolaTecnicaFactory`, foi necessário modificar `SalaDeAula`? O que isso demonstra sobre o Abstract Factory?**

---

# Parte 8 — Desafio

Crie uma quarta família chamada **Escola EAD**:

```text
ProfessorEAD.java
MaterialEAD.java
AvaliacaoEAD.java
EscolaEADFactory.java
```

Acrescente ao menu:

```text
4 - Escola EAD
```

### Regra
Todos os objetos criados por `EscolaEADFactory` devem pertencer à família EAD. Não misture produtos de outras famílias.

---

# Entrega da atividade

**Data de entrega: 13/08/2026**

A atividade poderá ser realizada:

- **individualmente**; ou
- **em grupo**.

## Forma de entrega

O projeto deverá ser disponibilizado em um **repositório no GitHub pessoal** do aluno.

No caso de trabalho em grupo, o projeto poderá ser publicado no GitHub de **um dos integrantes**, mas o arquivo `README.md` do repositório deverá informar claramente o nome de **todos os participantes do grupo**.

O repositório deverá conter:

1. O projeto Java funcionando;
2. Os quatro arquivos criados para a Escola Técnica;
3. A alteração realizada em `Aplicacao.java`;
4. As respostas das perguntas 1 a 9;
5. Uma captura de tela mostrando a opção `3 - Escola técnica` funcionando;
6. Opcionalmente, o desafio `Escola EAD`.

## Identificação no README do GitHub

Acrescente ao `README.md` do repositório:

```text
Disciplina: Design de Software
Atividade: Padrão Abstract Factory
Data de entrega: 13/08/2026

Aluno(s):
- Nome do aluno 1
- Nome do aluno 2
- Nome do aluno 3
```

## Link para entrega

Na data da entrega, deverá ser **até dia 18/08/2026**.

Exemplo:

```text
https://github.com/seu-usuario/abstract-factory-escola
```

> Antes de enviar o link, verifique se o repositório está acessível e se o projeto pode ser visualizado corretamente.

---

# Aprendizado esperado

Ao final, o aluno deverá compreender que **Abstract Factory cria famílias de objetos relacionados sem fazer o cliente depender diretamente das classes concretas**.

No projeto, `SalaDeAula` continua trabalhando com as interfaces `Professor`, `MaterialDidatico` e `Avaliacao`, enquanto cada fábrica concreta decide quais implementações serão criadas.
