# ATIVIDADE #

Disciplina: Design de Software
Atividade: Padrão Abstract Factory
Data de entrega: 13/08/2026

Aluno(s):
Heloisa Rodrigues Mota

<p align="center">
  <img src="https://i.pinimg.com/originals/27/12/66/271266dd0bc7e09bef419e60b96cf256.gif" width="200">
</p>

### Pergunta 1 - O que muda na saída quando você escolhe Escola Pública ou Escola Privada?
A pública foca mais no currículo padronizado, com apostilas e livros didáticos. As avaliações são bimestrais.
A privada foca em recursos digitais, com contéudo personalizado. Suas avaliações são constantes, com projetos e atividades online.


## Parte 5 — Código com erro proposital  ##
### Pergunta 2 - Onde está o problema? Por que usar ```MaterialEscolaPrivada``` dentro de ```EscolaTecnicaFactory``` não é adequado?
ERRO: ```return new MaterialEscolaPrivada();```
Pois deve retornar o material da Escola Técnica.


### Pergunta 3 — O programa compila? Sabendo que ```MaterialEscolaPrivada``` implementa ```MaterialDidatico```, responda: O Java necessariamente apresentará erro de compilação ou esse é principalmente um erro de projeto/design? Explique.


Não é um erro de compilação, ele vai aparecer o texto do material didático da Escola Privada. Portanto, isso é um erro de projeto/design.

### Pergunta 4 — Como corrigir?
Complete:  ```return new MaterialEscolaTecnica();```

## Parte 6 — Identifique os elementos do padrão ##


| Elemento | Classe no projeto |
|---|---|
| Abstract Factory |  |
| Concrete Factory da escola pública | EscolaPublicaFactory.java |
| Concrete Factory da escola privada | EscolaPrivadaFactory.java |
| Concrete Factory da escola técnica | EscolaTecnicaFactory.java |
| Abstract Product Professor | Professor.java |
| Abstract Product Material | Material.java |
| Abstract Product Avaliação | Avaliacao.java |
| Cliente que utiliza a fábrica | Aplicacao.java |

---

# Parte 7 — Perguntas de compreensão

### Pergunta 5
**Qual é a função da interface `EscolaFactory`?**
É a interface que faz o acoplamento dos métodos.

### Pergunta 6
**Qual é a diferença entre `EscolaFactory` e `EscolaTecnicaFactory`?**
EscolaFactory funciona como o molde para a criação dos tipos de escola, que no caso é a Escola Tecnica, onde pode ser criado objetos individuais dos objetos moldes da EscolaFactory.

### Pergunta 7
**Por que `SalaDeAula` não precisa saber se está trabalhando com uma escola pública, privada ou técnica?**
Porque ela é o molde da SalaDeAula, onde posso atribuir características para qual escola eu quiser.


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
Pois assim posso criar objetos diferentes com a mesma interface de Professor.

### Pergunta 9
**Ao acrescentar `EscolaTecnicaFactory`, foi necessário modificar `SalaDeAula`? O que isso demonstra sobre o Abstract Factory?**
Não. O Abstract Factory cria famílias de objetos, facilitando a criação de objetos diferentes mas com características parecidas.

---




