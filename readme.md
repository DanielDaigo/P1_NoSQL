# Prova Prática - Banco de Dados Não Relacional (MongoDB)

**Aluno:** Daniel

## Instruções de execução

O ambiente foi configurado com Docker utilizando a imagem oficial do MongoDB.

Para subir o banco:

```bash
docker compose up -d
```

Para acessar o MongoDB com o mongosh:

```bash
docker exec -it mongodb_prova mongosh
```

## 0. Criação do banco e inserção de dados

```javascript
use escola

db.alunos.insertMany([
  {
    nome: "Daniel",
    idade: 38,
    curso: "Engenharia de Software",
    notas: [8, 9, 9.5],
    endereco: { cidade: "Maricá", estado: "RJ" }
  },
  {
    nome: "Diogo",
    idade: 35,
    curso: "ADS",
    notas: [7, 8, 7.5],
    endereco: { cidade: "Maricá", estado: "RJ" }
  },
  {
    nome: "Mateus",
    idade: 20,
    curso: "Engenharia de Software",
    notas: [6, 7.5, 8],
    endereco: { cidade: "Niterói", estado: "RJ" }
  },
  {
    nome: "Ana Paula",
    idade: 30,
    curso: "Nutrição",
    notas: [9, 9, 10],
    endereco: { cidade: "Maricá", estado: "RJ" }
  },
  {
    nome: "Carlos Silva",
    idade: 19,
    curso: "ADS",
    notas: [5, 6.5, 7],
    endereco: { cidade: "São Gonçalo", estado: "RJ" }
  }
])
```

![Inserindo os dados no banco](img/Inserindo%20os%20dados%20no%20banco.png)

## Consultas realizadas

### 1. Buscar todos os alunos

```javascript
db.alunos.find();
```

![Buscar todos os alunos](img/1.Buscar%20todos%20os%20alunos.png)

### 2. Buscar alunos do curso ADS

```javascript
db.alunos.find({ curso: "ADS" });
```

![Buscar alunos do curso ADS](img/2.Buscar%20Alunos%20do%20curso%20ads.png)

### 3. Buscar alunos com idade maior que 21

```javascript
db.alunos.find({ idade: { $gt: 21 } });
```

![Buscar aluno com idade maior a 21](img/3.Buscar%20aluno%20com%20idade%20maior%20a%2021.png)

### 4. Atualizar a idade de um aluno

```javascript
db.alunos.updateOne({ nome: "Daniel" }, { $set: { idade: 39 } });
```

![Atualizar idade de um aluno](img/4.Atualizar%20idade%20de%20um%20aluno.png)

### 5. Adicionar uma nova nota a um aluno

```javascript
db.alunos.updateOne({ nome: "Mateus" }, { $push: { notas: 8.5 } });
```

![Adicionar uma nova nota a um aluno](img/5.Adicionar%20uma%20nova%20nota%20a%20um%20aluno.png)

### 6. Remover um aluno

```javascript
db.alunos.deleteOne({ nome: "Carlos Silva" });
```

![Remover um aluno](img/6.Remover%20um%20aluno.png)

### 7. Média de notas por aluno

```javascript
db.alunos.aggregate([
  {
    $project: {
      nome: 1,
      media: { $avg: "$notas" },
    },
  },
]);
```

![Média de notas por aluno](img/7.M%C3%A9dia%20de%20notas%20por%20aluno.png)

### 8. Quantidade de alunos por curso

```javascript
db.alunos.aggregate([
  {
    $group: {
      _id: "$curso",
      quantidade: { $sum: 1 },
    },
  },
]);
```

![Quantidade de alunos por curso](img/8.Quantidade%20de%20alunos%20por%20curso.png)
