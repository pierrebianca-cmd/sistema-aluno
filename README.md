# sistema-aluno 

git add app.js
git commit -m "criar arquivo app.js"
let nomeAluno = "João Silva"; // String
let notaFinal = 8.5;         // Number
let aprovado = true;         // Boolean

console.log(`Aluno: ${nomeAluno} | Nota: ${notaFinal} | Aprovado: ${aprovado}`);
let nomeAluno = "João Silva";
let notaFinal = 8.5;
let aprovado = true;

// Alterado para mais informações
console.log(`--- Resumo do Aluno ---`);
console.log(`Nome: ${nomeAluno}`);
console.log(`Nota Final: ${notaFinal.toFixed(1)}`);
console.log(`Status: ${aprovado ? "Aprovado" : "Reprovado"}`);



# Sistema Aluno
Um sistema simples para gerenciar dados de alunos.

**Aluno:** [Seu Nome]

## Como executar
1. Certifique-se de ter o Node.js instalado.
2. No terminal, navegue até a pasta do projeto.
3. Execute: `node app.js`

git checkout -b feature/mensagem-detalhada

git add README.md
git commit -m "adiciona README do projeto"

git checkout -b feature/mensagem-detalhada

git add app.js
git commit -m "melhora a visualização no console.log"

git checkout main
git merge feature/mensagem-detalhada
