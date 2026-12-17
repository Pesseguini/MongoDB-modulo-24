///Selecione todos os estudantes, ordenando pelo nome em ordem alfabética.

db.estudantes.find({}).sort({ nome: 1 })

///Selecione todos os estudantes do curso de QA.

db.estudantes.find(
  {curso: "QA"}
)


///Selecione todos os estudantes com nota maior ou igual a 7.
db.estudantes.find(
  {nota: {$gte:7}}
)

///Selecione todos os estudantes que possuem a palavra “Pedro” no nome.
db.estudantes.find(
  { nome: { $regex: "Pedro" } }
)


///Selecione todos os estudantes que fazem mais de um curso.

db.estudantes.find(
  {curso: {$type: "array"}},
  {nome: 1, curso: 1, _id:0}
)

///Selecione todos os professores com cargo igual a Professor.

db.professores.find({ cargo: "Professor" })

OBS:Na collection não há esse campo de cargo, pois a própria collection se chama "professores", porém quis ilustrar na busca, para que fque claro meu entendimento sobre.

///Selecione todos os professores que lecionam o curso de QA.

db.Professores.find(
  {curso: "QA"},
  {nome: 1, curso: 1, _id:0}
)

///Selecione todos os professores que lecionam mais de um curso.

db.professores.find(
  {curso:{$type:"array"}},
  {nome: 1, curso: 1, _id:0}
)
///Liste apenas o nome e a nota dos estudantes do curso de SQL.

db.estudantes.find(
  {curso:"SQL"},
  {nome: 1, nota: 1, _id:0}
)
///Conte quantos estudantes existem por curso.
db.estudantes.aggregate([
  { $group: { _id: "$curso", total: { $sum: 1 } } }
])

OBS: Não sei se passou esse conteúdo nos vídeos, não me recordo, mas acabei buscando e encontrei a maneira de fazer com o 'Aggregate'