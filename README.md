html

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Organizador de Tarefas</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <h1>Organizador de Tarefas</h1>

    <input type="text" id="tarefaInput" placeholder="Digite uma tarefa">
    <button id="adicionarBtn">Adicionar Tarefa</button>

    <ul id="listaTarefas"></ul>

    <script src="script.js"></script>
</body>
</html>

css

.concluida {
    text-decoration: line-through;
    color: gray;
}

JS


const input = document.getElementById("tarefaInput");
const botaoAdicionar = document.getElementById("adicionarBtn");
const lista = document.getElementById("listaTarefas");

botaoAdicionar.addEventListener("click", function () {
    if (input.value.trim() === "") {
        return;
    }

    const li = document.createElement("li");
    li.textContent = input.value;

    const botaoRemover = document.createElement("button");
    botaoRemover.textContent = "Remover";

    li.addEventListener("click", function () {
        li.classList.toggle("concluida");
    });

    botaoRemover.addEventListener("click", function (event) {
        event.stopPropagation(); // evita marcar como concluída
        lista.removeChild(li);
    });

    li.appendChild(botaoRemover);
    lista.appendChild(li);

    input.value = "";
});
